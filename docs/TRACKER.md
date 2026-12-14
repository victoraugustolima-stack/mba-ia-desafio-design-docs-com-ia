# Tracker de Rastreabilidade

Cada item identificado nos documentos tem aqui sua origem na reunião ou no código.

**Como ler**

- **Fonte `TRANSCRICAO`:** a localização traz o horário e o falante em `TRANSCRICAO.md`. Trechos múltiplos são separados por ponto e vírgula, com o principal primeiro.
- **Fonte `CODIGO`:** a localização é o caminho de um arquivo existente no repositório.
- **Tipo "Detalhamento proposto":** o item **não foi dito na reunião**. Preenche uma lacuna de implementação, e a localização indica a fala ou o arquivo de que deriva. No FDD esses itens têm o símbolo ◆ e aguardam validação do time.
- **Tipo "Alternativa plausível":** alternativa não levantada por ninguém, incluída para dar contraste à decisão. A localização aponta a decisão correspondente.
- **Tipo "Questão surgida na redação":** dúvida que a reunião não levantou. A localização aponta a fala que a originou.
- Em riscos, trade-offs, critérios de aceite, métricas e nomes de log, a localização aponta a fala ou o arquivo que motiva o item. A consequência descrita pode ser dedução de quem redigiu.
- Os itens `FDD-DET-*` consolidam, para validação, pontos que também aparecem em outras seções do FDD. Por isso alguns assuntos têm duas linhas.

**Cobertura:** 254 itens, 221 com fonte na transcrição (87%) e 33 com fonte no código (13%).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-PROB-01 | docs/PRD.md | Contexto | Clientes consultam GET /orders repetidamente; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Contexto | Atlas pode migrar para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-CEN-01 | docs/PRD.md | Cenário de uso | Cliente assina apenas SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Cenário de uso | Cliente fora do ar por duas horas recebe os eventos ao voltar | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | docs/PRD.md | Cenário de uso | Secret vazada em log é rotacionada com 24 h para migrar | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-CEN-04 | docs/PRD.md | Cenário de uso | Cliente investiga falha pelo histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-05 | docs/PRD.md | Cenário de uso | Administrador reenvia evento da DLQ | TRANSCRICAO | [09:18] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Zero mudanças de status sem evento correspondente | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | 100% dos eventos entregues ou registrados na DLQ | TRANSCRICAO | [09:15] Diego |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Três clientes solicitantes com webhook ativo | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Entrega em três sprints; Atlas espera para fim de novembro | TRANSCRICAO | [09:46] Larissa; [09:45] Marcos |
| PRD-FORA-01 | docs/PRD.md | Fora de escopo | E-mail ao cliente em caso de falha, adiado | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | docs/PRD.md | Fora de escopo | Painel visual é projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-05 | docs/PRD.md | Fora de escopo | Garantia de ordem global | TRANSCRICAO | [09:14] Marcos |
| PRD-FORA-06 | docs/PRD.md | Fora de escopo | Múltiplos workers em paralelo | TRANSCRICAO | [09:13] Diego |
| PRD-FORA-07 | docs/PRD.md | Fora de escopo | Arquivamento de linhas entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-08 | docs/PRD.md | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com customer, URL e status; secret devolvida na criação | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro por status aplicado na inserção da outbox | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Notificar mudança de status ao endpoint cadastrado | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Conteúdo do payload JSON, como retrato do momento da mudança | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Headers de identificação, momento do envio e assinatura | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Novas tentativas em 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Registrar falha definitiva com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Replay manual por ADMIN, com registro do autor | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Rotação de secret pela API com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Histórico dos últimos 100 envios | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Recusar URL sem https com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Menos de 10 s, com polling de 2 s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Evento e status gravados na mesma transação | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once com deduplicação pelo cliente | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Cliente lento não trava mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 com secret exclusiva por endpoint | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | TLS obrigatório | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Replay só para ADMIN; CRUD para qualquer role autenticada | TRANSCRICAO | [09:36] Sofia; [09:37] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Payload de até 64 KB, erro se ultrapassar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por chamada | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões do projeto, sem ferramentas novas | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-11 | docs/PRD.md | Restrição | Ordem só por pedido e com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-DEC-01 | docs/PRD.md | Decisão | Outbox transacional no MySQL | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Decisão | Worker separado em polling de 2 s | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão | Novas tentativas por quase 15 horas | TRANSCRICAO | [09:17] Larissa; [09:17] Diego |
| PRD-DEC-04 | docs/PRD.md | Decisão | Secret por endpoint com grace period de 24 h | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança com ao menos dois dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação de prazo e atualização dos clientes | TRANSCRICAO | [09:47] Marcos; [09:49] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Alteração no service de orders | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-05 | docs/PRD.md | Dependência | Sessão de revisão com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atraso leva a Atlas ao concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Cadastro de usuários público expõe dados de pedidos | CODIGO | `src/modules/auth/auth.routes.ts` |
| PRD-RISCO-03 | docs/PRD.md | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-04 | docs/PRD.md | Risco | Cliente lento atrasa os demais no worker único | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| PRD-RISCO-05 | docs/PRD.md | Risco | Volume alto de chamadas a um cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISCO-06 | docs/PRD.md | Risco | Falha definitiva sem aviso proativo | TRANSCRICAO | [09:37] Marcos |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Notificação de status assinado em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Status não assinado não gera notificação | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Cliente valida a assinatura | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | Parada de 2 h é coberta sem intervenção | TRANSCRICAO | [09:16] Diego |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Endpoint sem resposta leva o evento à DLQ com motivo | TRANSCRICAO | [09:18] Diego |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | Só ADMIN reenvia, com registro do autor | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | Secret antiga vale por 24 h após a troca | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de aceite | Histórico mostra os últimos 100 envios | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | docs/PRD.md | Critério de aceite | Cadastro com http é recusado | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-01 | docs/PRD.md | Teste | Testes ponta a ponta | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-02 | docs/PRD.md | Teste | Testes de integração da API no modelo existente | CODIGO | `tests/orders.test.ts` |
| PRD-TST-03 | docs/PRD.md | Teste | Regressão do fluxo de pedidos | CODIGO | `tests/orders.test.ts` |
| PRD-TST-04 | docs/PRD.md | Teste | Revisão de segurança de HMAC e secret | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-05 | docs/PRD.md | Teste | Acompanhamento pós-lançamento para decidir rate limiting e e-mail | TRANSCRICAO | [09:39] Diego; [09:37] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Chamada HTTP síncrona em changeStatus | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou similar | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger do MySQL | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | 3 tentativas ou retry indefinido | TRANSCRICAO | [09:16] Diego; [09:15] Diego |
| RFC-RISCO-01 | docs/RFC.md | Risco | Defeito na outbox bloqueia mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-02 | docs/RFC.md | Risco | Endpoints lentos ocupam o worker único | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| RFC-RISCO-03 | docs/RFC.md | Risco | Qualquer conta autenticada gerencia qualquer customer | CODIGO | `prisma/schema.prisma` |
| RFC-RISCO-04 | docs/RFC.md | Risco | Worker parado acumula eventos | TRANSCRICAO | [09:11] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Autorização do CRUD liberada por enquanto a qualquer role | TRANSCRICAO | [09:37] Sofia; [09:36] Marcos |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Aviso ao cliente sobre webhook com falhas | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Ordenação ao escalar; o efeito do retry surgiu na redação | TRANSCRICAO | [09:13] Diego |
| RFC-QA-05 | docs/RFC.md | Questão surgida na redação | Significado de "5 tentativas" | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| RFC-QA-06 | docs/RFC.md | Questão surgida na redação | Guarda da secret, assinatura na rotação, X-Timestamp e rede interna | TRANSCRICAO | [09:46] Sofia |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão Outbox no MySQL, na mesma transação do status | TRANSCRICAO | [09:08] Larissa; [09:06] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | HTTP síncrono | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Diego |
| ADR-001-ALT-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Injetar repository no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-001-ALT-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Filtrar assinantes no envio | TRANSCRICAO | [09:34] Diego; [09:34] Bruno |
| ADR-001-TR-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Falha na outbox reverte a mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-TR-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Crescimento da tabela; arquivamento fora de escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-TR-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Transação já pesada ganha consulta e escrita | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado, polling de 2 s | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Trigger do MySQL | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Vários workers em paralelo | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-002-TR-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Ordem só por pedido e com worker único | TRANSCRICAO | [09:13] Larissa |
| ADR-002-TR-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Limite de vazão com chamadas de até 10 s | TRANSCRICAO | [09:42] Diego |
| ADR-002-TR-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Segundo processo para operar | TRANSCRICAO | [09:11] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | 5 tentativas em 1m/5m/30m/2h/12h, DLQ e replay | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | 3 tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Marcar falha na própria outbox | TRANSCRICAO | [09:18] Diego |
| ADR-003-TR-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Evento pode chegar quase 15 h depois | TRANSCRICAO | [09:17] Diego |
| ADR-003-TR-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Replay depende de alguém perceber a falha | TRANSCRICAO | [09:37] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint, rotação com 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa plausível | Rotação sem período de convivência | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TR-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret precisa ser recuperável, ao contrário da senha com hash | CODIGO | `src/modules/auth/auth.service.ts` |
| ADR-004-TR-02 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret vazada vale por mais 24 h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TR-03 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Assinatura cobre só o corpo, não o X-Timestamp | TRANSCRICAO | [09:22] Sofia; [09:44] Diego |
| ADR-005 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa; [09:25] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-TR-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Deduplicação passa ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-TR-02 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Depende de documentação externa | TRANSCRICAO | [09:26] Marcos |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Id autoincremental na outbox | TRANSCRICAO | [09:51] Larissa |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa plausível | Ferramentas novas no módulo | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| ADR-006-TR-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | NotFoundError e ValidationError têm código fixo | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-TR-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Logger não mascara secret | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-TR-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Sem biblioteca de métricas ou tracing | CODIGO | `package.json` |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload renderizado na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Guardar order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-ALT-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Incluir itens do pedido | TRANSCRICAO | [09:43] Diego |
| ADR-007-TR-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Trade-off | Duplicação de conteúdo na outbox | TRANSCRICAO | [09:52] Larissa |
| ADR-007-TR-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Trade-off | Correção de formato não alcança eventos gravados | TRANSCRICAO | [09:52] Larissa |
| ADR-007-TR-03 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Detalhamento proposto | Payload como texto para preservar o corpo assinado | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Nenhum status confirmado sem evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Primeira tentativa em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Nenhuma chamada HTTP na transação | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Todo evento entregue ou na DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-OBJ-05 | docs/FDD.md | Detalhamento proposto | Nenhuma dependência nova, como desdobramento do reuso | TRANSCRICAO | [09:30] Larissa |
| FDD-EXC-01 | docs/FDD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-02 | docs/FDD.md | Fora de escopo | E-mail em caso de falha | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-03 | docs/FDD.md | Fora de escopo | Rate limiting de envio | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-04 | docs/FDD.md | Fora de escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-05 | docs/FDD.md | Fora de escopo | Múltiplos workers e particionamento | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-06 | docs/FDD.md | Fora de escopo | Arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-07 | docs/FDD.md | Detalhamento proposto | Criação de pedido não gera evento | TRANSCRICAO | [09:06] Diego |
| FDD-DADOS-01 | docs/FDD.md | Detalhamento proposto | Uma linha de outbox por webhook, com eventId comum | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| FDD-DADOS-02 | docs/FDD.md | Detalhamento proposto | Payload em MediumText | TRANSCRICAO | [09:22] Sofia; [09:24] Diego |
| FDD-DADOS-03 | docs/FDD.md | Detalhamento proposto | orderId sem FK por causa da exclusão de pedidos | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-04 | docs/FDD.md | Detalhamento proposto | Webhook em cascata a partir de Customer | CODIGO | `src/modules/customers/customer.service.ts` |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Emissão na outbox com publishWebhookEvent(tx, ...) | TRANSCRICAO | [09:41] Bruno; [09:06] Diego |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Ciclo do worker: selecionar, enviar, registrar | TRANSCRICAO | [09:08] Diego; [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com os cinco intervalos | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ em tabela própria e replay | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotação de secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Payload e headers enviados ao cliente | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Assinatura HMAC-SHA256 do corpo e rotação | TRANSCRICAO | [09:22] Sofia |
| FDD-ERRO-01 | docs/FDD.md | Erro previsto | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro previsto | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERRO-03 | docs/FDD.md | Detalhamento proposto | WEBHOOK_DEAD_LETTER_NOT_FOUND | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-04 | docs/FDD.md | Detalhamento proposto | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-05 | docs/FDD.md | Detalhamento proposto | WEBHOOK_ENDPOINT_UNAVAILABLE | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Detalhamento proposto | WEBHOOK_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-07 | docs/FDD.md | Detalhamento proposto | WEBHOOK_CONNECTION_ERROR | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-08 | docs/FDD.md | Detalhamento proposto | WEBHOOK_HTTP_ERROR | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-09 | docs/FDD.md | Detalhamento proposto | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Detalhamento proposto | Uso de WEBHOOK_SECRET_REQUIRED no envio; nome citado na reunião | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-11 | docs/FDD.md | Detalhamento proposto | WEBHOOK_INTERNAL_ERROR | TRANSCRICAO | [09:29] Larissa |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | DLQ como fallback, com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | Worker isolado da API | TRANSCRICAO | [09:11] Diego |
| FDD-RES-05 | docs/FDD.md | Detalhamento proposto | Órfãos em PROCESSING contam como falha | TRANSCRICAO | [09:24] Diego |
| FDD-RES-06 | docs/FDD.md | Detalhamento proposto | Encerramento ordenado do worker | CODIGO | `src/server.ts` |
| FDD-RES-07 | docs/FDD.md | Detalhamento proposto | Leitura limitada da resposta do cliente | TRANSCRICAO | [09:34] Marcos |
| FDD-LOG-01 | docs/FDD.md | Observabilidade | Log webhook_delivered | TRANSCRICAO | [09:29] Bruno |
| FDD-LOG-02 | docs/FDD.md | Observabilidade | Log webhook_delivery_failed | TRANSCRICAO | [09:29] Bruno |
| FDD-LOG-03 | docs/FDD.md | Observabilidade | Log webhook_dead_lettered | TRANSCRICAO | [09:18] Diego |
| FDD-LOG-04 | docs/FDD.md | Observabilidade | Log de auditoria do replay com userId | TRANSCRICAO | [09:36] Sofia |
| FDD-LOG-05 | docs/FDD.md | Observabilidade | Log webhook_worker_cycle_failed | TRANSCRICAO | [09:29] Bruno |
| FDD-MET-01 | docs/FDD.md | Observabilidade | Latência até a primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| FDD-MET-02 | docs/FDD.md | Observabilidade | Idade do pendente vencido mais antigo | TRANSCRICAO | [09:07] Bruno |
| FDD-MET-03 | docs/FDD.md | Observabilidade | Quantidade de pendentes | TRANSCRICAO | [09:07] Bruno |
| FDD-MET-04 | docs/FDD.md | Observabilidade | Taxa de sucesso por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-MET-05 | docs/FDD.md | Observabilidade | Entradas na DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-MET-06 | docs/FDD.md | Observabilidade | Envios por minuto por webhook | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| FDD-TRACE-01 | docs/FDD.md | Observabilidade | Rastreamento por requestId, orderId e eventId | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | docs/FDD.md | Integração | Chamada em changeStatus após o histórico | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Integração | Novas classes de erro | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-03 | docs/FDD.md | Integração | Reuso dos middlewares de erro e validação | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-04 | docs/FDD.md | Integração | Reuso de authenticate e requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-05 | docs/FDD.md | Integração | Composição e rotas | CODIGO | `src/app.ts` |
| FDD-INT-06 | docs/FDD.md | Integração | Entry point do worker e scripts | CODIGO | `src/server.ts` |
| FDD-INT-07 | docs/FDD.md | Integração | Mascarar secret no logger | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-08 | docs/FDD.md | Integração | Modelos novos e migration | CODIGO | `prisma/schema.prisma` |
| FDD-INT-09 | docs/FDD.md | Integração | Variável do tamanho do lote | CODIGO | `src/config/env.ts` |
| FDD-INT-10 | docs/FDD.md | Integração | Limpeza da DLQ em testes e seed | CODIGO | `tests/setup.ts` |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node.js 20 ou superior | CODIGO | `package.json` |
| FDD-DEP-02 | docs/FDD.md | Dependência | Prisma, MySQL, Zod, Pino e uuid já presentes | CODIGO | `package.json` |
| FDD-DEP-03 | docs/FDD.md | Dependência | Migration apenas aditiva | CODIGO | `prisma/schema.prisma` |
| FDD-DEP-04 | docs/FDD.md | Detalhamento proposto | Ordem de implantação | TRANSCRICAO | [09:11] Diego |
| FDD-DEP-05 | docs/FDD.md | Restrição | Uma única instância do worker | TRANSCRICAO | [09:12] Diego |
| FDD-CA-01 | docs/FDD.md | Critério de aceite | Uma linha de outbox por assinante, com eventId comum | TRANSCRICAO | [09:44] Sofia; [09:25] Diego |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Sem assinante, sem linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Falha na outbox reverte tudo | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Vetor de assinatura reproduzível | TRANSCRICAO | [09:20] Sofia |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | Seis chamadas com mesmo X-Event-Id e depois DLQ | TRANSCRICAO | [09:17] Diego; [09:25] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Interrupção em 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de aceite | Evento órfão volta à fila ou vai à DLQ | TRANSCRICAO | [09:24] Diego; [09:15] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | Replay só para ADMIN, com log do autor | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Duas assinaturas dentro das 24 h; depois, só a nova | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-11 | docs/FDD.md | Critério de aceite | Payload acima de 64 KB não é enviado | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-CA-12 | docs/FDD.md | Critério de aceite | Secret ausente de logs e respostas de leitura | TRANSCRICAO | [09:22] Diego |
| FDD-CA-13 | docs/FDD.md | Critério de aceite | Excluir pedido cancelado não remove evento | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CA-14 | docs/FDD.md | Critério de aceite | Testes existentes continuam passando | CODIGO | `tests/orders.test.ts` |
| FDD-CA-15 | docs/FDD.md | Critério de aceite | Replays simultâneos: só um é aceito | TRANSCRICAO | [09:18] Diego |
| FDD-CA-16 | docs/FDD.md | Critério de aceite | Remover ou inativar webhook não afeta os demais | TRANSCRICAO | [09:21] Bruno |
| FDD-CA-17 | docs/FDD.md | Critério de aceite | Remover webhook não derruba mudança de status | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CA-18 | docs/FDD.md | Critério de aceite | Primeira entrega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-RISCO-01 | docs/FDD.md | Risco | Endpoint lento ocupa o worker | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISCO-02 | docs/FDD.md | Risco | Erro na emissão impede mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-03 | docs/FDD.md | Risco | Registro público aceita role ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-RISCO-04 | docs/FDD.md | Risco | URL apontando para a rede interna; não discutido, levar à revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-RISCO-05 | docs/FDD.md | Risco | Crescimento das tabelas | TRANSCRICAO | [09:08] Diego |
| FDD-RISCO-06 | docs/FDD.md | Risco | Worker parado sem alerta | TRANSCRICAO | [09:11] Diego |
| FDD-RISCO-07 | docs/FDD.md | Risco | Mudanças de status simultâneas geram eventos duplicados | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DET-01 | docs/FDD.md | Detalhamento proposto | Linha por webhook com eventId compartilhado | TRANSCRICAO | [09:44] Sofia; [09:25] Diego |
| FDD-DET-02 | docs/FDD.md | Detalhamento proposto | Tabela webhook_deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-DET-03 | docs/FDD.md | Detalhamento proposto | Payload como texto | TRANSCRICAO | [09:22] Sofia |
| FDD-DET-04 | docs/FDD.md | Detalhamento proposto | Sem FK em orderId; cascata de Customer | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DET-05 | docs/FDD.md | Detalhamento proposto | Limite de 64 KB verificado no worker | TRANSCRICAO | [09:23] Sofia |
| FDD-DET-06 | docs/FDD.md | Detalhamento proposto | Duas assinaturas durante a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-DET-07 | docs/FDD.md | Detalhamento proposto | Formato da assinatura e da secret | TRANSCRICAO | [09:20] Sofia |
| FDD-DET-08 | docs/FDD.md | Detalhamento proposto | Secret visível só na criação e rotação | TRANSCRICAO | [09:31] Marcos; [09:22] Diego |
| FDD-DET-09 | docs/FDD.md | Detalhamento proposto | Só 2xx é sucesso; sem seguir redirecionamento | TRANSCRICAO | [09:23] Sofia; [09:42] Diego |
| FDD-DET-10 | docs/FDD.md | Detalhamento proposto | Replay reinicia tentativas e mantém eventId | TRANSCRICAO | [09:18] Diego |
| FDD-DET-11 | docs/FDD.md | Detalhamento proposto | Efeito de inativar e remover webhook | TRANSCRICAO | [09:21] Bruno; [09:18] Diego |
| FDD-DET-12 | docs/FDD.md | Detalhamento proposto | Órfão conta como falha; attempts sobe na reserva | TRANSCRICAO | [09:24] Diego; [09:12] Diego |
| FDD-DET-13 | docs/FDD.md | Detalhamento proposto | PENDING não é assinável | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-DET-14 | docs/FDD.md | Detalhamento proposto | Caminho de rotação, 202 no replay e códigos extras | TRANSCRICAO | [09:21] Sofia; [09:29] Larissa |
| FDD-DET-15 | docs/FDD.md | Detalhamento proposto | Tamanho do lote configurável, padrão 10 | TRANSCRICAO | [09:08] Diego |
| FDD-DET-16 | docs/FDD.md | Detalhamento proposto | 1 envio + 5 retentativas, 6 chamadas | TRANSCRICAO | [09:17] Diego |
| FDD-DET-17 | docs/FDD.md | Detalhamento proposto | Evento em retry pode ser ultrapassado | TRANSCRICAO | [09:12] Diego |
| FDD-DET-18 | docs/FDD.md | Detalhamento proposto | customerId no corpo do cadastro | TRANSCRICAO | [09:32] Larissa |
| FDD-DET-19 | docs/FDD.md | Detalhamento proposto | Linha FAILED mantida na outbox, com cópia na DLQ | TRANSCRICAO | [09:08] Diego; [09:18] Diego |
| FDD-DET-20 | docs/FDD.md | Detalhamento proposto | Leitura dos assinantes com FOR SHARE | TRANSCRICAO | [09:40] Bruno |
| FDD-DET-21 | docs/FDD.md | Detalhamento proposto | Métricas a partir de logs e banco | TRANSCRICAO | [09:30] Larissa |
