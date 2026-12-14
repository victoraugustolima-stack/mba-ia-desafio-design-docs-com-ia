# ADR-001: Padrão Outbox no MySQL existente

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Larissa, Bruno, Diego
- **Origem:** `TRANSCRICAO.md` [09:03]–[09:08], [09:34], [09:40]–[09:41]

## Contexto

Clientes B2B precisam ser avisados quando o status de um pedido muda. A mudança acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já valida a transição, movimenta estoque, atualiza `orders` e grava `order_status_history`.

Duas forças puxam em sentidos opostos. A transação já é pesada e não pode depender da rede de terceiros. E nenhuma mudança de status pode ser confirmada sem que o evento correspondente exista. Além disso, o sistema hoje só tem MySQL como infraestrutura, e o time é pequeno.

## Decisão

Gravar o evento em uma tabela `webhook_outbox`, **no mesmo MySQL e na mesma transação** que altera o status. Um processo separado ([ADR-002](ADR-002-worker-separado-em-polling.md)) lê a tabela e faz as chamadas HTTP.

- Commit do status implica evento registrado; rollback do status elimina o evento.
- Falha ao inserir na outbox **reverte a mudança de status**.
- A escrita é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação corrente. O `OrderService` não ganha dependência nova no construtor.
- O evento só é inserido se algum webhook do customer assina o status de destino.
- A chave primária é UUID, como no restante do schema.

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-001-ALT-01 | Chamada HTTP síncrona dentro de `changeStatus` | Um cliente lento travaria mudanças de status de outros pedidos, e um cliente fora do ar forçaria a pergunta sem boa resposta: reverter ou não o status? |
| ADR-001-ALT-02 | Redis Streams ou fila dedicada | Exige subir e operar mais infraestrutura, o que o time considerou *overengineering* para o seu tamanho. |
| ADR-001-ALT-03 | Injetar o repository de webhooks no `OrderService` | Acopla o módulo de pedidos a um repository inteiro quando basta uma função que receba o `tx`. |
| ADR-001-ALT-04 | Filtrar os assinantes no envio, e não na inserção | Gravaria linhas que ninguém quer receber. Filtrar na inserção economiza espaço na tabela. |

## Consequências

**Positivas**

- Atomicidade entre status e evento, garantida pelo próprio banco.
- Nenhuma infraestrutura nova para operar.
- O tempo de resposta de `PATCH /orders/:id/status` não passa a depender do cliente externo.

**Negativas**

- **ADR-001-TR-01:** a outbox passa a ser ponto de falha da mudança de status. Um defeito na inserção bloqueia a operação de pedidos. O time aceitou isso conscientemente: é preferível não mudar o status a mudar sem emitir o evento.
- **ADR-001-TR-02:** a tabela cresce continuamente. A leitura é protegida por índice em status e `created_at`, mas o arquivamento das linhas entregues (sugestão de 30 dias) ficou fora desta feature.
- **ADR-001-TR-03:** a transação ganha uma consulta (webhooks do customer) e, quando há assinante, uma escrita.

**Trade-off:** trocamos a reatividade e a vazão de um broker por consistência transacional e simplicidade operacional.
