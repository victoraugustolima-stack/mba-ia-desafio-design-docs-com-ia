# ADR-005: Entrega at-least-once com deduplicação por X-Event-Id

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Diego, Larissa, Sofia, Marcos
- **Origem:** `TRANSCRICAO.md` [09:24]–[09:26]

## Contexto

Com retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), há situações em que não dá para saber se o cliente processou o evento. Exemplos: ele processa e a resposta se perde, ou o worker cai entre receber o `200` e gravar o resultado. Reenviar pode duplicar; não reenviar pode perder.

## Decisão

- Garantir **at-least-once**: na dúvida, reenviar.
- Gerar um **UUID por evento** quando ele entra na outbox e enviá-lo no header **`X-Event-Id`**. O identificador não muda entre tentativas.
- A **deduplicação é responsabilidade do cliente**, e isso será documentado com destaque no portal de desenvolvedor.

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-005-ALT-01 | Exactly-once | Exigiria coordenação dos dois lados e muito mais complexidade. At-least-once com identificador "resolve 99% dos casos" ([09:25] Diego). |

## Consequências

**Positivas**

- Nenhum evento é perdido por incerteza sobre a entrega.
- O modelo é familiar a quem já integra com Stripe ou GitHub, citados na reunião.

**Negativas**

- **ADR-005-TR-01:** a responsabilidade passa para o cliente, ponto levantado pela Sofia. Quem não deduplicar pode agir duas vezes sobre o mesmo evento.
- **ADR-005-TR-02:** a garantia depende de documentação externa clara, sob responsabilidade do Marcos.

**Trade-off:** simplicidade e confiabilidade do nosso lado em troca de uma obrigação explícita no contrato com o cliente.
