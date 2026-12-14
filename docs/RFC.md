# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead), que assumiu abrir o documento de design ([09:50]) |
| **Status** | Em revisão |
| **Data** | 2026-12-13 (redação). A transcrição informa apenas "quinta-feira, 09:00" para a reunião |
| **Revisores** | Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (Produto) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhooks de saída quando o status de um pedido mudar. O evento é gravado em uma outbox no MySQL, na mesma transação que muda o status. Um worker separado lê essa tabela a cada 2 segundos e entrega os eventos por HTTPS, assinados com HMAC-SHA256.

A entrega é at-least-once, com 5 tentativas de reenvio ao longo de quase 15 horas (leitura a confirmar em RFC-QA-05) e uma DLQ com replay manual. Nenhuma infraestrutura nova é necessária. A estimativa é de três sprints, incluindo a revisão de segurança.

**O que pedimos aos revisores:** validar a proposta e fechar as questões da seção 6. RFC-QA-05 e RFC-QA-06 precisam de resposta **antes de codar**; RFC-QA-02, antes do deploy. Pedimos também o aval aos detalhamentos da [seção 14 do FDD](FDD.md#14-detalhamentos-propostos-para-validação), alguns visíveis ao cliente.

## 2. Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para ser notificadas em tempo real quando seus pedidos mudam de status. Hoje elas consultam `GET /orders` repetidamente, o que torna a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre.

Para esses clientes, "tempo real" significa **menos de 10 segundos**. O fluxo é só de saída: eles querem receber, não enviar.

O OMS não tem hoje nenhum mecanismo de eventos, filas ou notificação externa. A mudança de status ocorre em uma transação já carregada, em `src/modules/orders/order.service.ts`, que valida a transição, movimenta estoque e grava o histórico.

## 3. Proposta técnica

```mermaid
flowchart LR
    U[Operador ou integração] -->|PATCH /orders/:id/status| API[API OMS]
    subgraph MySQL
      O[(orders + history + estoque)]
      X[(webhook_outbox)]
      D[(webhook_dead_letter)]
    end
    API -->|mesma transação| O
    API -->|mesma transação| X
    W[Worker<br/>processo separado] -->|polling 2 s| X
    W -->|HTTPS + HMAC| C[Endpoint do cliente]
    W -->|retentativas esgotadas| D
    A[ADMIN] -->|replay| D
    D -->|volta como pendente| X
```

**Emissão.** Ao mudar o status, a API verifica se algum webhook do customer assina o novo status. Se sim, grava o evento com o payload já renderizado, na mesma transação. Se a gravação falhar, a mudança de status é revertida. ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md))

**Entrega.** Um worker único, em processo próprio, busca os pendentes mais antigos e faz a chamada HTTP com timeout de 10 segundos. ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md))

**Falhas.** O evento é reenviado após 1 min, 5 min, 30 min, 2 h e 12 h. Depois disso vai para a DLQ, de onde um `ADMIN` pode reenviá-lo. ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md))

**Confiança.** Cada endpoint tem sua secret, rotacionável com 24 horas de convivência. Só URLs `https` são aceitas. ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md))

**Contrato com o cliente.** Um evento pode chegar mais de uma vez, e o cliente deduplica por `X-Event-Id`. ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md))

**Configuração.** Uma API REST permite cadastrar, listar, editar e remover webhooks, rotacionar a secret e consultar entregas recentes. Ela segue os padrões dos módulos atuais. ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md))

Contratos, modelo de dados e algoritmo do worker estão no [FDD](FDD.md).

## 4. Alternativas consideradas

| ID | Alternativa | A favor | Trade-off que levou ao descarte |
|---|---|---|---|
| RFC-ALT-01 | Chamada HTTP síncrona em `changeStatus` | Mais simples, sem worker nem tabela | Cliente lento trava a mudança de status de outros pedidos. Cliente fora do ar obrigaria a reverter uma operação de negócio válida. |
| RFC-ALT-02 | Redis Streams ou similar | Mais reativo | Mais infraestrutura para um time pequeno operar; a outbox no MySQL existente resolve. |
| RFC-ALT-03 | Trigger do MySQL no lugar de polling | Reação imediata | Trigger só executa SQL e não avisa um processo externo. |
| RFC-ALT-04 | Garantia exactly-once | Cliente não precisaria deduplicar | Exige coordenação dos dois lados, com complexidade desproporcional. |
| RFC-ALT-05 | Retry com 3 tentativas ou indefinido | Falha rápida, ou persistência máxima | Três esgotam em cerca de 30 min, menos que uma manutenção já vista de 2 h. Indefinido deixa eventos pendurados para sempre. |

## 5. Impacto e riscos

**Impacto.** A única alteração em fluxo existente é em `OrderService.changeStatus`. O restante é aditivo: módulo novo, tabelas novas e um segundo processo para implantar.

| ID | Risco | Consequência | Encaminhamento |
|---|---|---|---|
| RFC-RISCO-01 | Defeito na escrita da outbox | Bloqueia mudanças de status | Aceito por decisão; coberto por testes ponta a ponta |
| RFC-RISCO-02 | Endpoints lentos ocupam o worker único por até 10 s por chamada | Outros clientes podem passar da meta de 10 s | Medir o atraso da fila e agir se ocorrer; opções no FDD |
| RFC-RISCO-03 | Qualquer conta autenticada pode gerir webhooks de qualquer customer | Exposição de dados de pedidos a terceiros | RFC-QA-02; recomendamos que bloqueie o deploy |
| RFC-RISCO-04 | Worker parado sem ninguém perceber | Eventos acumulam, sem perda | Monitorar o acúmulo na outbox |

## 6. Questões em aberto

### Levantadas na reunião e não decididas, ou adiadas

- **RFC-QA-01: Rate limiting de envio.** Se um cliente tiver 50 pedidos mudando em um minuto, receberá 50 chamadas. Ficou como "observar e decidir depois" ([09:38]–[09:39]).
- **RFC-QA-02: Autorização do CRUD.** A reunião liberou "qualquer role autenticada" por enquanto, com possível endurecimento futuro ([09:36]–[09:37]). O código atual torna o ponto mais urgente: usuários não têm vínculo com customers, e o registro de conta é público e permite escolher o papel `ADMIN`. Na prática, qualquer pessoa poderia receber pedidos alheios ou executar replay (evidências em FDD-RISCO-03). **Recomendação:** resolver os dois pontos antes de expor a feature. É mudança fora do escopo acordado e precisa de decisão do time.
- **RFC-QA-03: Aviso ao cliente sobre webhook com falhas.** E-mail ficou fora desta fase, "talvez próxima fase" ([09:37]).
- **RFC-QA-04: Ordenação.** Como manter a ordem por pedido ao escalar para vários workers ficou para o futuro ([09:13]). Já com um único worker, porém, um evento em retry pode ser ultrapassado pelo seguinte do mesmo pedido. **Pergunta:** aceitamos essa exceção, documentando-a para o cliente, ou seguramos os eventos posteriores do pedido, que poderiam esperar quase 15 horas? O FDD assume a primeira opção.

### Surgidas na redação deste documento

- **RFC-QA-05: Significado de "5 tentativas".** Os cinco intervalos e as "quase 15 horas" só fecham com 1 envio inicial mais 5 retentativas. Assumimos essa leitura; Diego e Larissa precisam confirmar.
- **RFC-QA-06: Pontos de segurança para a Sofia.** A revisão combinada é do código, no fim das sprints; estes pontos precisam de resposta antes, na sessão de design. (a) Como proteger a secret em repouso, já que ela precisa ser recuperável. (b) Como representar a assinatura durante as 24 horas de convivência; o FDD propõe enviar as duas no mesmo header. (c) O `X-Timestamp` não é coberto pela assinatura, o que limita seu uso contra replay. (d) Se URLs que apontam para a rede interna devem ser bloqueadas.

## 7. Decisões relacionadas

| ADR | Decisão |
|---|---|
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL existente |
| [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2 segundos |
| [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial e DLQ |
| [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint |
| [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto |
| [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload na inserção |
