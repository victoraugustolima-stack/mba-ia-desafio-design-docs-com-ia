# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Pronto para revisão de Bruno, Diego e Sofia |
| **Data** | 2026-12-13 (redação) |
| **Documentos relacionados** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

> **Como ler.** O símbolo **◆** indica *detalhamento proposto neste FDD*: um ponto que a reunião não fechou, mas sem o qual não dá para implementar. Os que mudam comportamento ou contrato estão reunidos na [seção 14](#14-detalhamentos-propostos-para-validação), com a decisão de que derivam, para serem confirmados na sessão de revisão. Critérios, riscos e métricas são redação deste documento a partir das decisões.

## 1. Contexto e motivação técnica

`OrderService.changeStatus` é o único ponto do sistema que altera o status de um pedido já criado. Ele roda em um `prisma.$transaction` que valida a transição, movimenta estoque, atualiza `orders` e grava `order_status_history`. Não há evento, fila nem notificação externa.

Este documento especifica como emitir um evento nessa transação e entregá-lo por HTTP ao cliente. O porquê de cada escolha está nos ADRs e não é repetido aqui.

## 2. Objetivos técnicos

| ID | Objetivo |
|---|---|
| FDD-OBJ-01 | Nenhum status confirmado sem o evento correspondente, quando houver assinante |
| FDD-OBJ-02 | Primeira tentativa de entrega em menos de 10 s após a mudança de status |
| FDD-OBJ-03 | Nenhuma chamada HTTP externa dentro da transação de pedidos |
| FDD-OBJ-04 | Todo evento de webhook ativo termina como entregue ou registrado na DLQ. Exceções: remover o webhook apaga os pendentes, e inativá-lo os retém (FDD-DET-11) |
| FDD-OBJ-05 | Nenhuma dependência de runtime nova em `package.json` ◆, como desdobramento da decisão de reuso máximo |

## 3. Escopo e exclusões

**Incluso:** emissão na outbox, worker, retry, DLQ e replay, assinatura e rotação, API de configuração e histórico de entregas.

**Excluído:**

| ID | Item | Situação |
|---|---|---|
| FDD-EXC-01 | Webhooks de entrada | Clientes só querem receber |
| FDD-EXC-02 | E-mail ao cliente em caso de falha | Adiado |
| FDD-EXC-03 | Rate limiting de envio | Observar e decidir depois |
| FDD-EXC-04 | Painel visual | Projeto do time de frontend |
| FDD-EXC-05 | Múltiplos workers e particionamento por `order_id` | Futuro |
| FDD-EXC-06 | Arquivamento de linhas entregues | Fora desta feature |
| FDD-EXC-07 | Evento na **criação** do pedido ◆ | A reunião tratou só de mudança de status; `OrderService.create` não é alterado |

## 4. Modelo de dados

Quatro tabelas novas em `prisma/schema.prisma`, seguindo as convenções atuais (UUID em `Char(36)`, campos em camelCase, `@@map` em snake_case). A reunião nomeou `webhook_outbox` e `webhook_dead_letter` e descreveu o cadastro do webhook. São ◆ a tabela de entregas, necessária para atender `GET /webhooks/:id/deliveries`, e as colunas da DLQ além de payload, motivo e data.

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  events                  Json      // lista de OrderStatus
  secret                  String    @db.VarChar(255)
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36) // sem FK, ver FDD-DADOS-03
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@unique([eventId, webhookId])
  @@index([status, createdAt])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  payload        String   @db.MediumText
  responseStatus Int?
  responseBody   String?  @db.MediumText
  errorCode      String?  @db.VarChar(64)
  durationMs     Int
  createdAt      DateTime @default(now())

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  outboxId     String    @db.Char(36) // sem FK: a evidência sobrevive à remoção do webhook
  eventId      String    @db.Char(36)
  webhookId    String    @db.Char(36)
  payload      String    @db.MediumText
  errorCode    String    @db.VarChar(64)
  reason       String    @db.Text
  attempts     Int
  createdAt    DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  @@index([webhookId])
  @@index([createdAt])
  @@map("webhook_dead_letter")
}
```

`Customer` recebe a relação inversa `webhooks Webhook[]`.

> **Secret em repouso: decisão pendente.** O schema acima guarda a secret em texto claro, só como ponto de partida. Como protegê-la é pergunta aberta para a Sofia (RFC-QA-06) e precisa ser respondida **antes** de criar a migration.

| ID | Regra | Motivo |
|---|---|---|
| FDD-DADOS-01 | Uma linha de outbox **por webhook assinante**, todas com o mesmo `eventId` ◆ | Cada endpoint tem seu próprio ciclo de retry, e o identificador continua "único por evento" |
| FDD-DADOS-02 | `payload` em `MediumText`, não em `Json` nem `Text` ◆ | `Json` no MySQL reordena chaves e muda o corpo assinado. `Text` comporta 65.535 bytes, um a menos que o limite de 64 KB |
| FDD-DADOS-03 | `orderId` sem chave estrangeira ◆ | `OrderService.delete` permite apagar pedidos `CANCELLED`. Com FK, o evento pendente impediria a exclusão ou seria apagado junto |
| FDD-DADOS-04 | `Webhook` em cascata a partir de `Customer` ◆ | Sem cascata, `CustomerService.delete` falharia com `P2003`, que o `error.middleware.ts` não trata e viraria erro 500 |

**Significado dos status da outbox:** `PENDING` aguarda envio ou retentativa; `PROCESSING` está em envio; `DELIVERED` recebeu 2xx; `FAILED` esgotou as tentativas e tem cópia na DLQ ◆. O replay reaproveita essa linha, então um futuro arquivamento não pode apagar linhas `FAILED` com replay possível.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (FDD-FLUXO-01)

1. `changeStatus` abre a transação, valida a transição, ajusta estoque, atualiza `orders` e grava o histórico, como hoje.
2. Em seguida, ainda na transação, chama `publishWebhookEvent(tx, order, from, to)`.
3. A função busca os webhooks **ativos** do customer, com `FOR SHARE`, e mantém só os que assinam o status de destino.
4. Sem assinantes, retorna sem gravar nada.
5. Com assinantes, gera um `eventId`, renderiza o payload uma única vez e insere uma linha por webhook.
6. Qualquer exceção se propaga e reverte a transação inteira, inclusive status, histórico e estoque.

```ts
// src/modules/webhooks/webhook.publisher.ts
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const webhooks = await tx.$queryRaw<{ id: string; events: OrderStatus[] }[]>`
    SELECT id, events FROM webhooks
    WHERE customerId = ${order.customerId} AND active = true
    FOR SHARE`;
  const targets = webhooks.filter((w) => w.events.includes(toStatus));
  if (targets.length === 0) return;

  const eventId = uuidv4();
  const payload = JSON.stringify({
    event_id: eventId,
    event_type: 'order.status_changed',
    timestamp: new Date().toISOString(),
    order_id: order.id,
    order_number: order.orderNumber,
    from_status: fromStatus,
    to_status: toStatus,
    customer_id: order.customerId,
    total_cents: order.totalCents,
  });

  await tx.webhookOutbox.createMany({
    data: targets.map((w) => ({ eventId, webhookId: w.id, orderId: order.id, payload })),
  });
}
```

> **Por que `FOR SHARE` ◆?** Um `findMany` comum leria o retrato do início da transação. Se um `DELETE /webhooks/:id` fosse confirmado nesse meio-tempo, o `createMany` violaria a chave estrangeira, e a mudança de status seria revertida com erro 500. Com a trava de leitura, a consulta vê o estado atual, e a remoção espera a transação terminar.

### 5.2 Processamento pelo worker (FDD-FLUXO-02)

O worker executa um ciclo, espera 2 segundos e repete. O processamento recebe suas dependências por parâmetro ◆, para ser testável sem esperar o relógio:

```ts
// src/modules/webhooks/webhook.processor.ts
export type CycleDeps = {
  prisma: PrismaClient;
  batchSize: number;
  fetch: typeof fetch;
  now: () => Date;
};
export async function runCycle(deps: CycleDeps): Promise<void>;
```

1. **Tratar órfãos ◆.** Com um único worker, uma linha em `PROCESSING` no início do ciclo só pode ter sobrado de uma queda ou exceção. O resultado daquela chamada é desconhecido, então ela conta como falha comum, com código `WEBHOOK_INTERNAL_ERROR`: aguarda o próximo intervalo ou, se era a última, vai à DLQ. É aqui que o cliente pode receber duplicidade, como prevê a garantia at-least-once.
2. **Selecionar.** Buscar os ids de um lote pequeno com `status = PENDING`, `nextAttemptAt <= agora` e webhook ativo, em ordem de `createdAt`.
3. **Reservar.** Para cada id, em sequência, um `updateMany` condicionado a `status = PENDING` **e** webhook ativo muda para `PROCESSING` e **incrementa `attempts`**. Se nenhuma linha for afetada, o webhook foi removido ou inativado durante o ciclo: ignorar.
4. **Carregar e validar.** Só agora ler evento, URL e secrets, para que uma edição ou rotação feita durante o lote já valha. Payload acima de 64 KB (65.536 bytes em UTF-8) ou webhook sem secret não é enviado: vai direto para a DLQ ◆.
5. **Assinar e enviar.** `POST` com os headers da [seção 6.2](#62-requisição-enviada-ao-cliente-fdd-contrato-08) e timeout de 10 s.
6. **Registrar.** Em uma transação, gravar a entrega e a transição da tabela abaixo. Se o webhook tiver sido removido durante o envio, a gravação falha com `P2003` ou `P2025`: descartar com log `info` e seguir para o próximo evento.

| Resultado | `status` | `nextAttemptAt` | `webhook_deliveries` | DLQ | Log |
|---|---|---|---|---|---|
| 2xx | `DELIVERED` | mantém | grava | não | `webhook_delivered` |
| Falha, `attempts` de 1 a 5 | `PENDING` | agora + intervalo `attempts` | grava | não | `webhook_delivery_failed` |
| Falha, `attempts` = 6 | `FAILED` | mantém | grava | grava | `webhook_dead_lettered` |
| Payload grande ou sem secret | `FAILED` | mantém | não, nada foi enviado | grava | `webhook_dead_lettered` |
| Órfão | como falha comum | como falha comum | não, resultado desconhecido | na 6ª | conforme a linha aplicável |

Incrementar `attempts` na reserva, e não no registro, é o que impede um evento que sempre quebra o worker de ser reenviado para sempre.

Uma exceção em um ciclo é registrada como `webhook_worker_cycle_failed`, e o laço continua.

> **Por que validar o tamanho no worker, e não na inserção?** Um erro dentro da transação reverteria a mudança de status. A decisão foi "a gente não envia", não "a gente bloqueia o pedido".

### 5.3 Retry (FDD-FLUXO-03)

`attempts` conta as chamadas já iniciadas. Após a falha de número `n`, a próxima ocorre depois do intervalo `n`. Os tempos acumulados abaixo não incluem a duração das chamadas nem o polling.

| Falha nº | Espera | Próxima chamada | Tempo desde a 1ª falha |
|---|---|---|---|
| 1 (envio inicial) | 1 min | 2ª (1ª retentativa) | 1 min |
| 2 | 5 min | 3ª | 6 min |
| 3 | 30 min | 4ª | 36 min |
| 4 | 2 h | 5ª | 2 h 36 min |
| 5 | 12 h | 6ª (5ª retentativa) | 14 h 36 min |
| 6 | não há | DLQ | não se aplica |

A leitura "1 envio + 5 retentativas" ◆ está justificada no [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) e aguarda confirmação (RFC-QA-05). O corpo e o `X-Event-Id` são idênticos em todas as chamadas; `X-Timestamp` muda a cada uma.

**Efeito na ordem.** Enquanto um evento espera nova tentativa, o seguinte do mesmo pedido pode ser entregue antes. Este FDD assume essa exceção ◆ até a decisão do time (RFC-QA-04). O cliente pode se orientar por `timestamp`, `from_status` e `to_status` do corpo.

### 5.4 DLQ e replay (FDD-FLUXO-04)

**Entrada na DLQ.** Na mesma transação que registra a última falha, a linha da outbox passa a `FAILED` e uma cópia é gravada em `webhook_dead_letter` com payload, código, motivo e data.

**Replay.** `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, só para `ADMIN`, em uma transação:

1. Buscar o item da DLQ. Se não existir, `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Se o webhook não existir mais ou estiver inativo, `WEBHOOK_ENDPOINT_UNAVAILABLE` ◆.
3. Preencher `replayedAt` e `replayedById` com `updateMany` condicionado a `replayedAt = null`. Se nenhuma linha for afetada, `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` ◆. A condição no `UPDATE` é o que barra dois replays simultâneos; uma leitura prévia não basta.
4. Devolver a linha da outbox de `FAILED` para `PENDING`, com `attempts = 0` e `nextAttemptAt = agora` ◆. O `eventId` é mantido, para o cliente continuar conseguindo deduplicar.
5. Depois do commit, registrar em log quem executou.

Se o evento falhar de novo até o fim, gera um novo item na DLQ.

## 6. Contratos públicos

### 6.1 API de configuração

Base `/api/v1`. Todas as rotas exigem `Authorization: Bearer <jwt>`. Corpos em camelCase, como no restante da API. Datas em ISO 8601.

| ID | Método e rota | Acesso | Sucesso |
|---|---|---|---|
| FDD-CONTRATO-01 | `POST /webhooks` | Qualquer role autenticada | 201 |
| FDD-CONTRATO-02 | `GET /webhooks?customerId=` | Qualquer role autenticada | 200 |
| FDD-CONTRATO-03 | `PATCH /webhooks/:id` | Qualquer role autenticada | 200 |
| FDD-CONTRATO-04 | `DELETE /webhooks/:id` | Qualquer role autenticada | 204 |
| FDD-CONTRATO-05 | `POST /webhooks/:id/rotate-secret` ◆ (caminho) | Qualquer role autenticada | 200 |
| FDD-CONTRATO-06 | `GET /webhooks/:id/deliveries` | Qualquer role autenticada | 200 |
| FDD-CONTRATO-07 | `POST /admin/webhooks/dead-letter/:id/replay` | `ADMIN` | 202 |

Erros comuns a todas: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`. Formato sempre `{ "error": { "code", "message", "details"? } }`.

#### FDD-CONTRATO-01: `POST /webhooks`

O `customerId` não vem do JWT, porque o token identifica o usuário do sistema. A reunião deixou a escolha entre corpo e path; este FDD adota o corpo ◆, como `POST /orders`. A secret é gerada por nós e **só aparece nesta resposta e na da rotação** ◆.

```json
// Request
{
  "customerId": "c3a1e7d4-5b92-4f06-a8de-1f4b7c6e2095",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

```json
// 201 Created
{
  "id": "7d1f4b20-93ce-4a58-b6e7-0c2d8a5f1e34",
  "customerId": "c3a1e7d4-5b92-4f06-a8de-1f4b7c6e2095",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<gerada pela plataforma>",
  "createdAt": "2026-01-15T13:00:00.000Z",
  "updatedAt": "2026-01-15T13:00:00.000Z"
}
```

`events` exige ao menos um status e aceita `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`. `PENDING` é recusado ◆: nenhuma transição de `src/modules/orders/order.status.ts` leva a ele, então a assinatura nunca dispararia. Valores repetidos são unificados ◆.

Erros: `400 WEBHOOK_INVALID_URL` (URL malformada, sem `https` ou com usuário e senha embutidos), `404 NOT_FOUND` (customer inexistente).

#### FDD-CONTRATO-02: `GET /webhooks?customerId=<uuid>&page=1&pageSize=20`

`customerId` é obrigatório. Usa a paginação padrão de `src/shared/http/response.ts`. A secret não é retornada. Customer inexistente responde 200 com lista vazia ◆, como o filtro de `GET /orders`.

```json
// 200 OK
{
  "data": [
    {
      "id": "7d1f4b20-93ce-4a58-b6e7-0c2d8a5f1e34",
      "customerId": "c3a1e7d4-5b92-4f06-a8de-1f4b7c6e2095",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T13:00:00.000Z",
      "updatedAt": "2026-01-15T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

#### FDD-CONTRATO-03: `PATCH /webhooks/:id`

Aceita `url`, `events` e `active`, todos opcionais. `customerId` e secret não são editáveis por aqui; campos desconhecidos são ignorados e `{}` não altera nada ◆, comportamento atual dos schemas Zod do projeto.

```json
// Request
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

```json
// 200 OK
{
  "id": "7d1f4b20-93ce-4a58-b6e7-0c2d8a5f1e34",
  "customerId": "c3a1e7d4-5b92-4f06-a8de-1f4b7c6e2095",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T13:00:00.000Z",
  "updatedAt": "2026-01-15T13:20:00.000Z"
}
```

Mudar `events` só afeta eventos futuros ◆. Mudar `url` vale também para os pendentes ◆. Com `active: false`, não são criados eventos novos, e os pendentes aguardam a reativação ◆.

Erros: `400 WEBHOOK_INVALID_URL`, `404 WEBHOOK_NOT_FOUND`.

#### FDD-CONTRATO-04: `DELETE /webhooks/:id`

Sem corpo; responde `204 No Content`. Remove o webhook, seus eventos pendentes e seu histórico de entregas. Itens na DLQ são preservados ◆.

Erros: `404 WEBHOOK_NOT_FOUND`.

#### FDD-CONTRATO-05: `POST /webhooks/:id/rotate-secret`

Sem corpo. A secret anterior segue válida por 24 horas.

```json
// 200 OK
{
  "id": "7d1f4b20-93ce-4a58-b6e7-0c2d8a5f1e34",
  "secret": "<nova secret>",
  "previousSecretExpiresAt": "2026-01-16T14:00:00.000Z"
}
```

Uma nova rotação durante as 24 horas descarta a secret mais antiga: só a atual e a imediatamente anterior convivem ◆. A troca usa `updateMany` condicionado à secret lida; se nenhuma linha for afetada, reler e repetir. Sem isso, duas rotações simultâneas devolveriam uma secret que nunca valeu.

Erros: `404 WEBHOOK_NOT_FOUND`.

#### FDD-CONTRATO-06: `GET /webhooks/:id/deliveries?page=1&pageSize=100`

Uma linha por tentativa ◆, da mais recente para a mais antiga. `pageSize` tem padrão e máximo de 100, de modo que a primeira página responde ao pedido de "últimos 100". Após um replay, `attempt` recomeça em 1 para o mesmo `eventId`.

```json
// 200 OK
{
  "data": [
    {
      "id": "e81c5d92-7a36-4f0b-9c14-5b3e6d7f8a21",
      "eventId": "5f0c2d1e-8a4b-4c7e-9d63-2b1f7a90c4e8",
      "attempt": 1,
      "success": false,
      "payload": "{\"event_id\":\"5f0c2d1e-8a4b-4c7e-9d63-2b1f7a90c4e8\",\"event_type\":\"order.status_changed\"}",
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_HTTP_ERROR",
      "durationMs": 412,
      "createdAt": "2026-01-15T14:03:24.010Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

O `payload` do exemplo está abreviado. Na API ele é devolvido completo e como texto, exatamente como foi assinado.

Erros: `404 WEBHOOK_NOT_FOUND`.

#### FDD-CONTRATO-07: `POST /admin/webhooks/dead-letter/:id/replay`

Sem corpo. Responde `202 Accepted` ◆ porque a entrega acontece depois, no worker.

```json
// 202 Accepted
{
  "deadLetterId": "0a9b8c7d-6e5f-4a3b-8c2d-1e0f9a8b7c6d",
  "eventId": "5f0c2d1e-8a4b-4c7e-9d63-2b1f7a90c4e8",
  "status": "PENDING",
  "replayedAt": "2026-01-16T09:30:00.000Z"
}
```

Erros: `403 FORBIDDEN` (role diferente de `ADMIN`), `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, `409 WEBHOOK_ENDPOINT_UNAVAILABLE`.

A reunião não pediu um endpoint para **listar** a DLQ. O `id` necessário ao replay vem do log `webhook_dead_lettered` ou de consulta ao banco.

### 6.2 Requisição enviada ao cliente (FDD-CONTRATO-08)

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracao.cliente.example
Content-Type: application/json
X-Event-Id: 5f0c2d1e-8a4b-4c7e-9d63-2b1f7a90c4e8
X-Webhook-Id: 7d1f4b20-93ce-4a58-b6e7-0c2d8a5f1e34
X-Timestamp: 2026-01-15T14:03:23.604Z
X-Signature: sha256=ee0a08ecfa33c205c1130ec3e52e81ec305f3454f0a2ba9370b3f2d703240da7

{"event_id":"5f0c2d1e-8a4b-4c7e-9d63-2b1f7a90c4e8","event_type":"order.status_changed","timestamp":"2026-01-15T14:03:22.120Z","order_id":"9b2f6c1a-3d47-4e5b-8f10-6a7c2e9d5b31","order_number":"ORD-000042","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"c3a1e7d4-5b92-4f06-a8de-1f4b7c6e2095","total_cents":459900}
```

| Header | Conteúdo |
|---|---|
| `X-Event-Id` | UUID do evento, igual em todas as tentativas. Chave de deduplicação |
| `X-Webhook-Id` | Id do cadastro que originou o envio, útil para quem tem vários |
| `X-Timestamp` | Momento **deste envio**. O `timestamp` do corpo é o momento da mudança de status |
| `X-Signature` | `sha256=` seguido do HMAC-SHA256 do corpo, em hexadecimal ◆ (formato) |

O corpo traz só `total_cents` entre os campos de valor ◆; a reunião pediu "campos básicos", sem lista fechada.

**Semântica da resposta:** qualquer 2xx dentro de 10 s confirma a entrega. O status decide: se a leitura do corpo da resposta falhar ou estourar o tempo depois de um 2xx, o evento é `DELIVERED` e guarda-se o que foi lido ◆. Qualquer outro resultado é falha e segue para retry, inclusive 3xx e 4xx ◆. Redirecionamentos não são seguidos ◆, pois poderiam levar a um destino sem TLS.

### 6.3 Assinatura e rotação (FDD-CONTRATO-09)

```ts
// src/modules/webhooks/webhook.signer.ts
export function sign(body: string, secret: string): string {
  return `sha256=${createHmac('sha256', secret).update(body, 'utf8').digest('hex')}`;
}
```

- Assinar a mesma string que vai no corpo, sem serializar de novo.
- Durante as 24 horas após a rotação, `X-Signature` leva as duas assinaturas separadas por vírgula, primeiro a da secret nova: `sha256=<nova>,sha256=<anterior>` ◆. O cliente aceita se qualquer uma conferir. Pendente de validação da Sofia (RFC-QA-06).
- Secret gerada com `crypto.randomBytes(32)`, em hexadecimal ◆.

**Vetor de teste.** O corpo do exemplo em 6.2, com a secret `whsec_exemplo_nao_usar_em_producao`, produz exatamente a assinatura mostrada ali.

## 7. Matriz de erros

### Respostas da API

| ID | Código | HTTP | Quando ocorre |
|---|---|---|---|
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente em PATCH, DELETE, rotação ou entregas |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL malformada, com esquema diferente de `https` ou com usuário e senha embutidos ◆, que o `fetch` recusa |
| FDD-ERRO-03 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` ◆ | 404 | Item da DLQ inexistente no replay |
| FDD-ERRO-04 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` ◆ | 409 | Replay repetido do mesmo item |
| FDD-ERRO-05 | `WEBHOOK_ENDPOINT_UNAVAILABLE` ◆ | 409 | Replay para webhook removido ou inativo |

### Falhas de entrega

Gravadas em `webhook_dead_letter.errorCode` na falha final e, quando houve chamada, em `webhook_deliveries.errorCode`. O campo `reason` da DLQ leva um texto curto, como `HTTP 503`, nunca o corpo da resposta.

| ID | Código | Quando ocorre | Retry? |
|---|---|---|---|
| FDD-ERRO-06 | `WEBHOOK_TIMEOUT` ◆ | Sem resposta em 10 s | Sim |
| FDD-ERRO-07 | `WEBHOOK_CONNECTION_ERROR` ◆ | DNS, conexão recusada, falha de TLS e qualquer outra exceção do `fetch` | Sim |
| FDD-ERRO-08 | `WEBHOOK_HTTP_ERROR` ◆ | Resposta fora de 2xx | Sim |
| FDD-ERRO-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` ◆ | Payload acima de 64 KB. Nada é enviado | Não, vai à DLQ |
| FDD-ERRO-10 | `WEBHOOK_SECRET_REQUIRED` ◆ (uso) | Webhook com secret vazia no envio. O nome foi citado na reunião, sem definir quando ocorre. Como a secret é gerada por nós, indica dado corrompido. Nunca enviar sem assinatura | Não, vai à DLQ |
| FDD-ERRO-11 | `WEBHOOK_INTERNAL_ERROR` ◆ | Worker caiu ou lançou exceção durante o envio | Sim |

### Códigos existentes reaproveitados

`VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404, para customer) e `INTERNAL_SERVER_ERROR` (500, inclusive quando a gravação na outbox falha e reverte a mudança de status).

## 8. Estratégias de resiliência

| ID | Mecanismo | Definição |
|---|---|---|
| FDD-RES-01 | Timeout | 10 s por chamada, com `AbortSignal.timeout`, inclusive durante a leitura da resposta |
| FDD-RES-02 | Retry e backoff | 1 min, 5 min, 30 min, 2 h, 12 h |
| FDD-RES-03 | Fallback | DLQ em tabela própria, com replay manual |
| FDD-RES-04 | Isolamento | Worker em processo separado. Queda da API não interrompe entregas, e vice-versa |
| FDD-RES-05 | Recuperação de queda ◆ | Órfãos em `PROCESSING` são tratados como falha no início de cada ciclo |
| FDD-RES-06 | Encerramento ordenado ◆ | Em `SIGTERM` e `SIGINT`: parar de reservar eventos, interromper a espera, aguardar o envio em curso e só então desconectar o Prisma. O prazo de encerramento do ambiente precisa superar 10 s |
| FDD-RES-07 | Resposta limitada ◆ | Ler no máximo 64 KB do corpo de resposta e cancelar o stream, para o cliente não esgotar a memória do worker |

## 9. Observabilidade

O projeto tem Pino e nenhuma biblioteca de métricas ou tracing. A reunião decidiu reusar ao máximo o que existe, mas não tratou de métricas. Este FDD propõe ◆ derivá-las de logs estruturados e de consultas ao banco. Os nomes de logs e métricas são ◆.

### Logs

Logger existente, com `logger.child({ component: 'webhook-worker' })` para distinguir do serviço HTTP, já que o campo `service` do logger é fixo.

| ID | Evento | Nível | Campos |
|---|---|---|---|
| FDD-LOG-01 | `webhook_delivered` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `durationMs` |
| FDD-LOG-02 | `webhook_delivery_failed` | warn | os anteriores, mais `errorCode` e `nextAttemptAt` |
| FDD-LOG-03 | `webhook_dead_lettered` | error | `deadLetterId`, `eventId`, `webhookId`, `errorCode`, `attempts` |
| FDD-LOG-04 | `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId`. **Auditoria exigida pela segurança**. Se `LOG_LEVEL` estiver acima de `info`, o log some; `replayedAt` e `replayedById` ficam no banco como registro permanente |
| FDD-LOG-05 | `webhook_worker_cycle_failed` | error | `err` |

Nunca registrar secret, assinatura ou payload. O logger atual **não mascara** o campo `secret` (ver FDD-INT-07).

### Métricas

| ID | Métrica | Fonte | Para quê |
|---|---|---|---|
| FDD-MET-01 | Latência até a primeira tentativa | Diferença entre a **primeira** `webhook_deliveries.createdAt` de cada par evento e webhook e `webhook_outbox.createdAt`. Não filtrar por `attempt = 1`, que se repete após replay | Meta de 10 s |
| FDD-MET-02 | Idade do pendente vencido mais antigo | `agora - min(nextAttemptAt)` das linhas `PENDING` vencidas **de webhooks ativos** | Detectar worker parado ou saturado |
| FDD-MET-03 | Quantidade de pendentes | `webhook_outbox` | Acúmulo |
| FDD-MET-04 | Taxa de sucesso por webhook | `webhook_deliveries` | Identificar cliente com problema |
| FDD-MET-05 | Entradas na DLQ | `webhook_dead_letter` | Falhas permanentes |
| FDD-MET-06 | Envios por minuto, por webhook | `webhook_deliveries` | Subsidiar a decisão sobre rate limiting |

FDD-MET-01 inclui a duração da própria chamada, pois a entrega é gravada ao final. Para isolar a espera, subtrair `durationMs`.

### Tracing

Sem biblioteca dedicada, o rastreamento é feito por correlação de identificadores (FDD-TRACE-01):

`http_request` (`requestId` e id do pedido no `path`) → `webhook_outbox` (`orderId`, `eventId`) → logs do worker (`eventId`, `webhookId`, `attempt`) → cliente (`X-Event-Id`)

O `eventId` é a chave a pedir ao cliente em um chamado de suporte.

## 10. Integração com o sistema existente

| ID | Arquivo | Alteração |
|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | Chamar `publishWebhookEvent` em `changeStatus` |
| FDD-INT-02 | `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts` | Novas classes de erro `WEBHOOK_*` |
| FDD-INT-03 | `src/middlewares/error.middleware.ts` e `src/middlewares/validate.middleware.ts` | Nenhuma, apenas reuso |
| FDD-INT-04 | `src/middlewares/auth.middleware.ts` | Nenhuma, apenas reuso de `authenticate` e `requireRole` |
| FDD-INT-05 | `src/app.ts` e `src/routes/index.ts` | Montar o módulo e registrar as rotas |
| FDD-INT-06 | `src/server.ts`, `src/config/database.ts`, `package.json` | Modelo para o worker e novos scripts |
| FDD-INT-07 | `src/shared/logger/index.ts` | Mascarar secrets |
| FDD-INT-08 | `prisma/schema.prisma` | Modelos da seção 4 e nova migration |
| FDD-INT-09 | `src/config/env.ts` e `.env.example` | Variável do tamanho do lote |
| FDD-INT-10 | `tests/setup.ts` e `prisma/seed.ts` | Limpar `webhook_dead_letter`, que não tem cascata |

### FDD-INT-01: emissão em `changeStatus`

A chamada entra depois da gravação do histórico e antes da releitura do pedido (hoje, entre as linhas 167 e 169). O construtor de `OrderService` e a assinatura de `changeStatus` não mudam.

```ts
await tx.orderStatusHistory.create({ /* como hoje */ });

await publishWebhookEvent(tx, order, from, to); // novo

const refreshed = await tx.order.findUnique({ /* como hoje */ });
```

O `order` passado é o lido no início da transação, com `status` ainda antigo. Por isso a função recebe `from` e `to` e não usa `order.status`.

### FDD-INT-02 e FDD-INT-03: erros

- `NotFoundError` fixa o código `NOT_FOUND`. `WebhookNotFoundError` deve estender `AppError` diretamente, com 404 e `WEBHOOK_NOT_FOUND`.
- `BadRequestError` e `ConflictError` aceitam código e servem de base para as demais.
- `error.middleware.ts` já converte qualquer `AppError` em resposta, sem alteração.
- **Cuidado com a URL inválida.** `validate.middleware.ts` transforma todo `ZodError` em `VALIDATION_ERROR`. Para validar `https` no schema Zod, como pedido, e ainda responder `WEBHOOK_INVALID_URL`, o refinamento deve **lançar** o erro de domínio. O middleware repassa exceções que não sejam `ZodError` ◆.

```ts
// src/modules/webhooks/webhook.schemas.ts
const httpsUrlSchema = z.string().max(2048).superRefine((value) => {
  const url = URL.canParse(value) ? new URL(value) : null;
  if (url?.protocol !== 'https:' || url.username || url.password) {
    throw new WebhookInvalidUrlError();
  }
});
```

### FDD-INT-04: autorização

O router administrativo aplica `authenticate` e `requireRole('ADMIN')`, como `src/modules/users/user.routes.ts` já faz. Ver FDD-RISCO-03 sobre a fragilidade atual dessa proteção.

### FDD-INT-05: composição

Em `src/app.ts`, `buildControllers` instancia repository, service e controller, como nos demais módulos. Em `src/routes/index.ts`, `Controllers` ganha `webhooks`, e `buildApiRouter` registra `/webhooks` e `/admin/webhooks`.

### FDD-INT-06: entry point do worker

`src/worker.ts` segue a estrutura de `src/server.ts` (função `bootstrap`, tratamento de `SIGINT` e `SIGTERM`, log `fatal` em falha de inicialização), trocando o servidor HTTP pelo laço de polling. **Não copiar o `shutdown`**: o atual chama `process.exit(0)` sem esperar trabalho em curso, o que aqui geraria entregas duplicadas a cada deploy (ver FDD-RES-06). Importar `prisma` de `src/config/database.ts` já cria uma instância própria, pois é outro processo.

```json
"worker": "node --env-file=.env dist/worker.js",
"worker:dev": "tsx watch --env-file=.env src/worker.ts"
```

`tsconfig.build.json` já inclui `src/**/*.ts`, então `npm run build` gera `dist/worker.js` sem ajuste. O worker carrega `src/config/env.ts` e, portanto, precisa do mesmo `.env` da API, inclusive `JWT_SECRET`.

### FDD-INT-07: logger

Acrescentar `'secret'`, `'*.secret'`, `'previousSecret'` e `'*.previousSecret'` a `redactPaths`. O curinga cobre só um nível, então nunca registrar o objeto `Webhook` inteiro. Hoje a lista cobre senha e tokens, e um log com `{ webhook: { secret } }` sai em texto claro.

### FDD-INT-09: configuração

`WEBHOOK_BATCH_SIZE` entra no `envSchema` com valor padrão, sugerido em **10** ◆. Sem padrão, `src/config/env.ts` encerraria a API e os testes em qualquer `.env` antigo. Com espera de 2 s entre ciclos, o lote também limita a vazão: 10 equivale a no máximo 5 eventos por segundo.

### Estrutura do módulo novo

```text
src/worker.ts
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts
├── webhook.repository.ts
├── webhook.routes.ts
├── webhook.schemas.ts
├── webhook.publisher.ts   # publishWebhookEvent
├── webhook.processor.ts   # ciclo do worker
└── webhook.signer.ts      # HMAC
```

Esses arquivos ainda não existem; serão criados na implementação.

## 11. Dependências e compatibilidade

| ID | Item | Observação |
|---|---|---|
| FDD-DEP-01 | Node.js 20 ou superior | Já exigido em `package.json`. Fornece `fetch`, `AbortSignal.timeout` e `node:crypto`, dispensando cliente HTTP externo ◆ |
| FDD-DEP-02 | Prisma 5.22, Zod, Pino, uuid e MySQL 8.0 | Já presentes em `package.json` e `docker-compose.yml` |
| FDD-DEP-03 | Migration | Só cria tabelas. Nenhuma coluna existente muda |
| FDD-DEP-04 | Ordem de implantação ◆ | Migration, depois API, depois worker. Sem webhooks cadastrados, a API nova não grava nada na outbox |
| FDD-DEP-05 | Uma única instância do worker | No deploy, parar a antiga antes de subir a nova. Duas simultâneas quebram a ordem, e uma trataria como órfão o que a outra está enviando |

A API atual permanece compatível: contratos e códigos de resposta de pedidos não mudam.

## 12. Critérios de aceite técnicos

Testes do worker inserem o webhook direto no banco com URL `http://` local, pois a API só aceita `https` e o worker não revalida o esquema. O tempo é simulado por `now` e antecipando `nextAttemptAt`.

| ID | Critério |
|---|---|
| FDD-CA-01 | Mudança de status com um assinante cria uma linha na outbox; com dois assinantes, duas linhas com o mesmo `eventId` |
| FDD-CA-02 | Sem assinante para o status de destino, nenhuma linha é criada |
| FDD-CA-03 | Falha na inserção da outbox mantém status, histórico e estoque inalterados |
| FDD-CA-04 | A assinatura do vetor da seção 6.3 é reproduzida byte a byte |
| FDD-CA-05 | Endpoint que sempre responde 500 recebe 6 chamadas com o mesmo `X-Event-Id`. A cada falha, `nextAttemptAt` fica 1 min, 5 min, 30 min, 2 h e 12 h à frente, e na sexta o evento vai à DLQ |
| FDD-CA-06 | Endpoint que não responde é interrompido em cerca de 10 s e registrado como `WEBHOOK_TIMEOUT` |
| FDD-CA-07 | Evento deixado em `PROCESSING` volta à fila com o mesmo `eventId`; se já estava na sexta tentativa, vai à DLQ |
| FDD-CA-08 | Replay por `OPERATOR` responde 403. Por `ADMIN`, 202, com log contendo o `userId`, e o evento é reenviado com o mesmo `X-Event-Id` |
| FDD-CA-09 | Cadastro com `http://` responde 400 `WEBHOOK_INVALID_URL` |
| FDD-CA-10 | Com `previousSecretExpiresAt` no futuro, o header leva duas assinaturas; no passado, só a nova |
| FDD-CA-11 | Linha de outbox com payload acima de 64 KB, inserida pelo teste, vai à DLQ sem nenhuma chamada HTTP |
| FDD-CA-12 | O valor da secret não aparece nos logs de criação, rotação, entrega e falha final, nem nas respostas de `GET` e `PATCH` |
| FDD-CA-13 | Excluir um pedido cancelado não remove seu evento pendente |
| FDD-CA-14 | Os testes existentes em `tests/orders.test.ts` continuam passando |
| FDD-CA-15 | Dois replays simultâneos do mesmo item: um responde 202, o outro 409 |
| FDD-CA-16 | Remover ou inativar um webhook durante um ciclo não interrompe a entrega dos demais, e o inativado não recebe nada |
| FDD-CA-17 | Remover um webhook durante uma mudança de status não faz a mudança falhar |
| FDD-CA-18 | Com endpoint saudável e sem fila, a primeira entrega ocorre em menos de 10 s |

## 13. Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| FDD-RISCO-01 | Um endpoint lento ocupa o worker: dez eventos sem resposta somam até 100 s de bloqueio. Como a ordem é por `createdAt`, retentativas e filas de webhooks reativados passam à frente dos eventos novos | Média | Alto | Acompanhar FDD-MET-02. Se ocorrer, limitar eventos por webhook em cada lote ou processar webhooks diferentes em paralelo no mesmo processo ◆ |
| FDD-RISCO-02 | Erro na emissão impede mudanças de status | Baixa | Alto | Decisão aceita. Função pequena, sem rede, com FDD-CA-03 e testes ponta a ponta |
| FDD-RISCO-03 | `POST /auth/register` é público (`src/modules/auth/auth.routes.ts`) e aceita `role: "ADMIN"` (`src/modules/auth/auth.schemas.ts`), e `User` não tem vínculo com `Customer` (`prisma/schema.prisma`). Qualquer pessoa pode cadastrar webhook para qualquer customer ou executar replay | Alta | Alto | Fora do escopo desta feature, mas deve ser decidido antes do deploy (RFC-QA-02) |
| FDD-RISCO-04 | URL `https` apontando para a rede interna faz o worker acessar serviços privados | Média | Alto | Não discutido na reunião. Levar à revisão da Sofia (RFC-QA-06) |
| FDD-RISCO-05 | Crescimento de `webhook_outbox` e `webhook_deliveries` | Média | Médio | Índices definidos. Arquivamento fica para depois |
| FDD-RISCO-06 | Worker parado sem alerta | Média | Alto | Alertar sobre FDD-MET-02. Nenhum evento se perde |
| FDD-RISCO-07 | `changeStatus` lê o status sem trava e atualiza só por `id`. Duas mudanças simultâneas do mesmo pedido podem ser confirmadas, e agora isso geraria dois eventos com ids diferentes, que o cliente não consegue deduplicar | Baixa | Médio | Corrida que já existe hoje. Recomendação: tornar o `UPDATE` condicional ao status lido, antes de mexer no estoque, e responder conflito se nada mudar. Como altera o fluxo de pedidos além do combinado, precisa do aval do time |

## 14. Detalhamentos propostos, para validação

Pontos marcados com ◆ que mudam comportamento ou contrato. Devem ser confirmados na sessão de revisão que a Larissa vai marcar com Bruno e Diego ([09:50]).

| ID | Proposta | Deriva de |
|---|---|---|
| FDD-DET-01 | Uma linha de outbox por webhook, com `eventId` compartilhado | Vários webhooks por cliente ([09:44] Sofia) e id único por evento ([09:25] Diego) |
| FDD-DET-02 | Tabela `webhook_deliveries` | Histórico com resposta e tempo ([09:34] Marcos) |
| FDD-DET-03 | Payload como texto (FDD-DADOS-02) | Assinatura sobre o corpo ([09:22] Sofia) |
| FDD-DET-04 | `orderId` sem FK e cascata a partir de `Customer` | Exclusões em `src/modules/orders/order.service.ts` e `src/modules/customers/customer.service.ts` |
| FDD-DET-05 | Limite de 64 KB verificado no worker, com envio direto à DLQ | "A gente não envia" ([09:23] Sofia) |
| FDD-DET-06 | Duas assinaturas no header durante a rotação | Secret antiga válida em paralelo ([09:21] Sofia) |
| FDD-DET-07 | Formato `sha256=<hex>` e secret de 32 bytes aleatórios | HMAC-SHA256 ([09:20] Sofia) |
| FDD-DET-08 | Secret visível só na criação e na rotação | Devolvida na criação ([09:31] Marcos) e histórico de vazamento ([09:22] Diego) |
| FDD-DET-09 | Só 2xx é sucesso, e o status decide; redirecionamentos não são seguidos | TLS obrigatório ([09:23] Sofia) |
| FDD-DET-10 | Replay reinicia as tentativas, mantém o `eventId` e é único por item | "Recoloca na outbox como pendente" ([09:18] Diego) |
| FDD-DET-11 | Webhook inativo retém os pendentes; `DELETE` apaga os pendentes e preserva a DLQ | Estado ativo ([09:21] Bruno) e DLQ como evidência ([09:18] Diego) |
| FDD-DET-12 | Órfão conta como falha, e `attempts` sobe na reserva | At-least-once ([09:24] Diego) e worker único ([09:12] Diego) |
| FDD-DET-13 | Criação do pedido não gera evento; `PENDING` não é assinável | Evento definido como mudança de status ([09:06] Diego) e `src/modules/orders/order.status.ts` |
| FDD-DET-14 | Caminho `rotate-secret`, resposta 202 no replay e códigos de erro adicionais | Endpoint de rotação ([09:21] Sofia) e prefixo `WEBHOOK_` ([09:29] Larissa) |
| FDD-DET-15 | `WEBHOOK_BATCH_SIZE` configurável, padrão 10 | "Batch pequeno" ([09:08] Diego) |
| FDD-DET-16 | 1 envio + 5 retentativas, 6 chamadas no total | Cinco intervalos e "quase 15 horas" ([09:17] Diego) |
| FDD-DET-17 | Evento em retry pode ser ultrapassado pelo seguinte do mesmo pedido | Processamento em ordem de `created_at` ([09:12] Diego) |
| FDD-DET-18 | `customerId` no corpo do cadastro | "No body ou no path" ([09:32] Larissa) |
| FDD-DET-19 | Linha `FAILED` mantida na outbox, com cópia na DLQ | Status "falhou" ([09:08] Diego) e tabela separada ([09:18] Diego) |
| FDD-DET-20 | Leitura dos assinantes com `FOR SHARE` | Inserção na mesma transação ([09:40] Bruno) |
| FDD-DET-21 | Métricas a partir de logs e banco, sem biblioteca nova | Reuso máximo ([09:30] Larissa) |

### Verificação feita durante a redação

O schema, a emissão, a validação de URL, a assinatura e o ciclo do worker foram montados em uma cópia descartável do repositório, com MySQL 8.0 e Node 20. Os 15 testes existentes e 19 novos passaram. Foram cobertos FDD-CA-01 a FDD-CA-07, FDD-CA-09, FDD-CA-11, FDD-CA-13, FDD-CA-14, FDD-CA-16 e FDD-CA-17. De FDD-CA-10 foi testado o caso das duas assinaturas, e de FDD-CA-15, a condição no banco.

Os endpoints da seção 6.1, `src/worker.ts` e a migration não foram implementados. O código da prova não faz parte da entrega, portanto esse resultado não é reproduzível a partir deste repositório. Nenhum código da aplicação foi alterado neste repositório.
