# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Larissa, Diego, Bruno, Marcos, Sofia
- **Origem:** `TRANSCRICAO.md` [09:14]–[09:19], [09:35]–[09:36], [09:42]

## Contexto

Endpoints de clientes ficam indisponíveis. Já houve cliente com duas horas de parada em manutenção planejada. A política precisa cobrir indisponibilidades reais sem manter eventos pendurados para sempre, e o que falhar de vez precisa continuar disponível para diagnóstico e reenvio.

## Decisão

- Timeout de **10 segundos** por chamada. Sem resposta nesse prazo, é falha.
- **5 tentativas com backoff de 1 min, 5 min, 30 min, 2 h e 12 h.**
- Esgotadas as tentativas, o evento vai para a tabela **`webhook_dead_letter`**, com payload, motivo da falha e timestamp.
- O reprocessamento é **manual**, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente. Exige role `ADMIN` e registra quem executou.

### Leitura adotada para "5 tentativas"

A reunião fechou "5 tentativas" e cinco intervalos. Cinco intervalos só cabem se houver um envio inicial **mais cinco retentativas**, ou seja, até 6 chamadas HTTP. É essa a leitura documentada, porque é a única compatível com a conta feita na própria reunião: "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). A soma dos intervalos é 14 h 36 min.

Se a intenção fosse 5 chamadas no total, o intervalo de 12 h nunca seria usado e a janela cairia para 2 h 36 min. A confirmação está em aberto no [RFC](../RFC.md) (RFC-QA-05).

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-003-ALT-01 | 3 tentativas | Esgotaria em cerca de 30 minutos, menos que a manutenção de duas horas já observada em um cliente. |
| ADR-003-ALT-02 | Retry indefinido com backoff | O evento ficaria pendurado para sempre se o cliente sumisse. |
| ADR-003-ALT-03 | Apenas marcar como `failed` na outbox, sem tabela de DLQ | Polui a leitura da outbox principal e deixa uma evidência pior para debug e reprocessamento. |

## Consequências

**Positivas**

- Cobre indisponibilidades de até 14 h 36 min sem intervenção humana.
- Todo evento de webhook ativo tem destino final conhecido: entregue ou na DLQ.
- A DLQ preserva o que foi enviado e o motivo da falha.

**Negativas**

- **ADR-003-TR-01:** um evento pode chegar quase 15 horas depois do fato. O payload é um retrato do momento da mudança ([ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)), e o cliente precisa tratá-lo assim.
- **ADR-003-TR-02:** o replay depende de alguém perceber a falha. A notificação proativa por e-mail ao cliente foi adiada.

**Trade-off:** mais persistência significa mais atraso possível. Preferimos entregar tarde a descartar cedo, com um teto explícito.
