# ADR-002: Worker em processo separado, com polling de 2 segundos

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Larissa, Bruno, Diego, Marcos
- **Origem:** `TRANSCRICAO.md` [09:08]–[09:14], [09:28]–[09:30]

## Contexto

Com os eventos na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), algo precisa lê-los e entregá-los. O requisito de produto é que a notificação chegue em menos de 10 segundos. O MySQL não oferece um mecanismo como o `LISTEN/NOTIFY` do PostgreSQL para acordar um processo externo.

## Decisão

- **Processo próprio.** Uma nova entry point `src/worker.ts`, ao lado de `src/server.ts`, iniciada por `npm run worker`. A lógica de processamento fica em `src/modules/webhooks/`.
- **Polling a cada 2 segundos**, buscando um lote pequeno dos eventos pendentes mais antigos.
- **Uma única instância do worker** nesta fase, processando em ordem de `created_at`.
- **Mesma stack e mesmo banco**, com uma instância própria de `PrismaClient`, pois ela é por processo.

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-002-ALT-01 | Trigger do MySQL para reagir na hora | Trigger só executa SQL. Avisar o worker exigiria improviso, como escrever em arquivo ou bater em um endpoint. |
| ADR-002-ALT-02 | Worker dentro do processo da API | Um restart da API derrubaria também as entregas. |
| ADR-002-ALT-03 | Vários workers em paralelo desde já | Perde a ordem por pedido. Exigiria particionar por `order_id` ou usar lock pessimista, o que foi deixado para quando houver necessidade. |

## Consequências

**Positivas**

- API e worker reiniciam de forma independente.
- O polling acrescenta no máximo 2 segundos, folgado em relação à meta de 10.
- Nenhum controle de concorrência entre workers é necessário.

**Negativas**

- **ADR-002-TR-01:** a ordenação é uma **limitação conhecida**. Vale por pedido e só enquanto houver um único worker; não existe garantia global. O retry também a afeta: se o evento `PAID` falha e aguarda nova tentativa, o `PROCESSING` seguinte pode ser entregue antes. Esse segundo caso não foi discutido na reunião e está no [RFC](../RFC.md) como questão em aberto (RFC-QA-04).
- **ADR-002-TR-02:** um único worker é um limite de vazão. Como cada chamada pode ocupar até 10 segundos (timeout), endpoints lentos atrasam os demais.
- **ADR-002-TR-03:** passa a existir um segundo processo para implantar e monitorar. Se ele parar, os eventos se acumulam em silêncio, sem se perder.

**Trade-off:** aceitamos até 2 segundos de latência e vazão limitada em troca de um modelo de execução simples e com ordem previsível.
