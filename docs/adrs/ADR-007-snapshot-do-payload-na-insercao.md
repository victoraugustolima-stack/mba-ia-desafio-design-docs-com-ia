# ADR-007: Snapshot do payload no momento da inserção

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Larissa, Diego, Bruno
- **Origem:** `TRANSCRICAO.md` [09:43]–[09:44], [09:51]–[09:52]

## Contexto

Entre a mudança de status e a entrega podem passar segundos ou quase 15 horas ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)). Nesse intervalo o pedido pode mudar de novo. Era preciso decidir se a outbox guarda o conteúdo pronto ou só a referência ao pedido.

## Decisão

Renderizar o payload **na inserção** e armazená-lo pronto na outbox. O worker envia o que está gravado, sem reler o pedido.

O payload é enxuto: identificação do evento, dados da transição, identificadores do pedido e do customer e campos básicos como `total_cents`. **Os itens do pedido não são enviados**; o cliente os consulta na API se precisar.

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-007-ALT-01 | Guardar só `order_id` e renderizar no envio | O evento refletiria o estado do pedido na hora do envio, não na hora da mudança, gerando "caso esquisito" ([09:52] Larissa). |
| ADR-007-ALT-02 | Incluir os itens do pedido no payload | Infla a mensagem sem necessidade; a consulta do pedido já existe na API. |

## Consequências

**Positivas**

- O evento descreve fielmente a transição, mesmo entregue com atraso.
- Todas as tentativas enviam o mesmo corpo, o que torna a assinatura reproduzível.
- O worker não depende do módulo de pedidos. Isso importa porque `OrderService.delete` (`src/modules/orders/order.service.ts`) permite apagar pedidos cancelados que ainda tenham evento pendente.

**Negativas**

- **ADR-007-TR-01:** o conteúdo do pedido é duplicado em cada evento e ocupa mais espaço.
- **ADR-007-TR-02:** corrigir o formato do payload não altera eventos já gravados.
- **ADR-007-TR-03:** (proposta do FDD, não discutida na reunião) para o corpo assinado ser idêntico em todas as tentativas, o payload deve ser guardado como texto. O tipo `JSON` do MySQL normaliza a ordem das chaves e os espaços.

**Trade-off:** mais armazenamento em troca de fidelidade histórica e independência entre emissão e entrega.
