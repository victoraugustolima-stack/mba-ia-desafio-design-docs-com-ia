# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Produto** | Order Management System (OMS) |
| **Responsável de produto** | Marcos (Product Manager) |
| **Status** | Em revisão |
| **Data** | 2026-12-13 (redação). A reunião é anterior; a transcrição informa só "quinta-feira, 09:00" |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto

Clientes B2B do OMS poderão cadastrar endereços HTTPS para ser avisados automaticamente quando o status de seus pedidos mudar. Cada cliente escolhe os status que quer receber, valida a autenticidade das mensagens e consulta o histórico do que foi enviado.

A feature nasce de um pedido formal de três clientes: Atlas Comercial, MaxDistribuição e Nova Cargo. A solução técnica foi definida em reunião entre produto, engenharia e segurança. Este documento trata do *por quê* e do *o quê*.

## 2. Problema e motivação

Hoje, para saber se um pedido mudou, o cliente consulta `GET /orders` repetidamente.

| ID | Problema | Efeito |
|---|---|---|
| PRD-PROB-01 | Integração por consulta repetida | Lenta e cara para o cliente |
| PRD-PROB-02 | Risco de perda de cliente | A Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre |

O OMS não tem hoje nenhum mecanismo de notificação externa, então não há alternativa à consulta repetida.

## 3. Público-alvo e cenários de uso

**Público:**

- **Cliente B2B integrador.** Tem sistemas próprios que reagem a mudanças de pedido. Usa a API do OMS com um usuário que o representa.
- **Administrador do OMS.** Trata entregas que falharam de forma definitiva.

| ID | Cenário |
|---|---|
| PRD-CEN-01 | Um cliente quer saber só quando o pedido é enviado e entregue. Cadastra um webhook para `SHIPPED` e `DELIVERED` e para de consultar a API. |
| PRD-CEN-02 | O sistema do cliente fica duas horas fora do ar em manutenção planejada. Ao voltar, recebe as notificações do período sem pedir nada. |
| PRD-CEN-03 | O cliente descobre que sua secret apareceu em um log. Pede uma nova pela API e tem 24 horas para atualizar seus sistemas sem perder mensagens. |
| PRD-CEN-04 | O cliente diz que não recebeu um aviso. Ele consulta o histórico e vê que seu próprio endpoint respondeu com erro. |
| PRD-CEN-05 | Um evento falhou até o fim das tentativas. Um administrador o reenvia depois que o cliente corrige o problema. |

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
|---|---|---|---|
| PRD-OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | **Menos de 10 segundos** |
| PRD-OBJ-02 | Nunca perder uma mudança | Mudanças de status com assinante e sem evento registrado | **0** |
| PRD-OBJ-03 | Dar destino a todo evento | Eventos de webhooks ativos que terminam entregues ou registrados como falha definitiva | **100%** |
| PRD-OBJ-04 | Atender quem pediu | Clientes solicitantes com webhook ativo | **3 de 3** (Atlas, MaxDistribuição e Nova Cargo) |
| PRD-OBJ-05 | Cumprir o prazo | Entrega em produção, com revisão de segurança | **3 sprints**. A Atlas espera para o fim de novembro |

A meta de 10 segundos e o prazo vieram da reunião; as metas de PRD-OBJ-02 a PRD-OBJ-04 traduzem em número o que foi decidido. A reunião não definiu o percentil nem o período de medição de PRD-OBJ-01. O prazo também precisa de confirmação: foram citados "fim do trimestre" e "fim de novembro". Não foi informada uma linha de base do volume de consultas a `GET /orders`, por isso a redução desse volume não aparece com meta numérica. Ela vale ser acompanhada como indicador de adoção.

## 5. Escopo

### 5.1 Incluso

- Cadastro, listagem, edição e remoção de webhooks por API.
- Escolha dos status que cada webhook recebe.
- Entrega automática com novas tentativas em caso de falha.
- Assinatura das mensagens e rotação de secret.
- Histórico de entregas para o cliente.
- Reenvio manual, por administrador, de eventos com falha definitiva.

### 5.2 Fora de escopo

| ID | Item | Situação | Motivo |
|---|---|---|---|
| PRD-FORA-01 | Aviso por **e-mail** ao cliente quando o webhook falha | Adiado | Talvez na próxima fase, após medir o impacto |
| PRD-FORA-02 | **Painel visual** de webhooks | Descartado nesta fase | É projeto separado do time de frontend |
| PRD-FORA-03 | **Rate limiting** de envio | Em observação | Implementar só se virar problema |
| PRD-FORA-04 | **Webhooks de entrada**, do cliente para nós | Descartado | Os clientes só querem receber |
| PRD-FORA-05 | Garantia de **ordem global** entre pedidos | Descartado | Nunca foi pedida pelos clientes |
| PRD-FORA-06 | Vários workers em paralelo | Futuro | Não é necessário agora |
| PRD-FORA-07 | Arquivamento de eventos antigos | Fora desta feature | Tratado à parte |
| PRD-FORA-08 | Itens do pedido na mensagem | Descartado | O cliente consulta os detalhes na API |

## 6. Requisitos funcionais

| ID | Requisito |
|---|---|
| PRD-FR-01 | **Cadastrar webhook.** O usuário autenticado informa customer, URL e lista de status. O sistema gera a secret e a devolve na criação. |
| PRD-FR-02 | **Listar webhooks** de um customer. |
| PRD-FR-03 | **Editar webhook.** |
| PRD-FR-04 | **Remover webhook.** |
| PRD-FR-05 | **Filtrar por status.** Cada webhook recebe só os status que escolheu. Se nenhum webhook do customer quer o status, nenhum evento é gerado. |
| PRD-FR-06 | **Notificar mudança de status.** Toda mudança de status com assinante gera uma notificação ao endpoint cadastrado. |
| PRD-FR-07 | **Conteúdo da notificação.** JSON com identificador e tipo do evento, data e hora, id e número do pedido, status anterior e novo, customer e valor total. Reflete o pedido no momento da mudança. |
| PRD-FR-08 | **Identificar a notificação.** Cada envio informa o id do evento, o id do webhook, o momento do envio e a assinatura. |
| PRD-FR-09 | **Tentar de novo.** Em caso de falha, novas tentativas após 1 min, 5 min, 30 min, 2 h e 12 h. |
| PRD-FR-10 | **Registrar falha definitiva.** Esgotadas as tentativas, o evento é guardado com conteúdo, motivo e data. |
| PRD-FR-11 | **Reenviar manualmente.** Um administrador pode recolocar na fila um evento com falha definitiva. O sistema registra quem fez isso. |
| PRD-FR-12 | **Rotacionar a secret** pela API. A anterior continua válida por 24 horas. |
| PRD-FR-13 | **Consultar entregas.** O cliente vê os últimos 100 envios de um webhook, com sucesso ou falha, conteúdo, resposta e tempo de resposta. |
| PRD-FR-14 | **Recusar URL sem HTTPS** no cadastro e na edição, com erro de validação. |

## 7. Requisitos não funcionais

| ID | Categoria | Requisito |
|---|---|---|
| PRD-NFR-01 | Desempenho | Notificação em menos de 10 segundos; a busca por eventos ocorre a cada 2 segundos |
| PRD-NFR-02 | Consistência | Evento e mudança de status são gravados juntos: ou ambos, ou nenhum |
| PRD-NFR-03 | Confiabilidade | Entrega at-least-once: o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo id |
| PRD-NFR-04 | Isolamento | Um cliente lento ou fora do ar não interfere na mudança de status dos pedidos |
| PRD-NFR-05 | Segurança | Mensagens assinadas com HMAC-SHA256 e secret exclusiva por webhook |
| PRD-NFR-06 | Segurança | Tráfego só por TLS |
| PRD-NFR-07 | Segurança | Reenvio manual restrito à role `ADMIN`; demais operações, a qualquer usuário autenticado |
| PRD-NFR-08 | Limite | Mensagens de até 64 KB. Acima disso, erro e nada é enviado |
| PRD-NFR-09 | Limite | Até 10 segundos de espera pela resposta do cliente. Depois disso, conta como falha |
| PRD-NFR-10 | Manutenibilidade | Seguir os padrões atuais do projeto, sem ferramentas novas |
| PRD-NFR-11 | Ordenação | Ordem por pedido, só enquanto houver um único worker. É limitação conhecida; o efeito das novas tentativas está em aberto (RFC-QA-04) |

## 8. Decisões e trade-offs principais

| ID | Decisão | O que ganhamos | O que aceitamos | Detalhe |
|---|---|---|---|---|
| PRD-DEC-01 | Evento gravado junto com o status, no banco atual | Nenhum evento perdido, sem infraestrutura nova | Falha ao gravar o evento impede a mudança de status | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Processo separado que busca eventos a cada 2 s | Simplicidade e independência da API | Até 2 s a mais e um limite de vazão | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | Novas tentativas por quase 15 horas | Cobre paradas reais dos clientes | Um aviso pode chegar com muito atraso | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| PRD-DEC-04 | Secret por webhook, com 24 h de convivência na troca | Vazamento isolado e troca sem parada | Secret vazada ainda vale por 24 h | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-05 | Entrega at-least-once | Nenhuma perda por incerteza | O cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |

## 9. Dependências

| ID | Dependência | Responsável |
|---|---|---|
| PRD-DEP-01 | Revisão de segurança, com pelo menos 2 dias úteis, antes do deploy | Sofia |
| PRD-DEP-02 | Documentação no portal de desenvolvedor: integração via API e deduplicação em destaque | Marcos |
| PRD-DEP-03 | Confirmação do prazo com a Atlas e atualização dos clientes | Marcos |
| PRD-DEP-04 | Alteração no fluxo de mudança de status de pedidos | Time de Pedidos |
| PRD-DEP-05 | Sessão de revisão do design antes de começar a codar. Recomendamos incluir a Sofia, pelos pontos de RFC-QA-06 | Larissa, Bruno e Diego |

## 10. Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| PRD-RISCO-01 | O prazo estoura e a Atlas migra para um concorrente | Média | Alto | Escopo enxuto, três sprints já com a revisão de segurança e prazo a confirmar com o cliente |
| PRD-RISCO-02 | Dados de pedidos expostos a terceiros. O cadastro de usuários é público e qualquer conta gerencia webhooks de qualquer customer | Alta | Alto | Decidir a restrição de acesso antes do deploy ([RFC-QA-02](RFC.md#6-questões-em-aberto)) |
| PRD-RISCO-03 | Cliente não deduplica e processa o mesmo evento duas vezes | Média | Médio | Destaque na documentação do portal |
| PRD-RISCO-04 | Um cliente lento atrasa os avisos dos outros além dos 10 s | Média | Alto | Limite de 10 s por chamada e acompanhamento do atraso |
| PRD-RISCO-05 | Cliente recebe um volume alto de chamadas em pouco tempo | Média | Médio | Observar e implementar rate limiting se necessário |
| PRD-RISCO-06 | Falhas definitivas passam despercebidas, já que não há aviso proativo | Média | Médio | Histórico de entregas para o cliente e reenvio pelo administrador. E-mail fica para avaliação futura |

Probabilidades e impactos são avaliação de quem redigiu; a reunião levantou os riscos, mas não os classificou.

## 11. Critérios de aceitação

| ID | Critério |
|---|---|
| PRD-CA-01 | Com webhook ativo para `SHIPPED`, mudar um pedido para `SHIPPED` gera uma notificação em menos de 10 segundos |
| PRD-CA-02 | Mudar o mesmo pedido para um status não assinado não gera notificação |
| PRD-CA-03 | O cliente valida a assinatura com a secret recebida no cadastro |
| PRD-CA-04 | Um endpoint indisponível por 2 horas recebe a notificação depois que volta, sem intervenção |
| PRD-CA-05 | Um endpoint que nunca responde leva o evento à lista de falhas definitivas, com motivo registrado |
| PRD-CA-06 | Um administrador consegue reenviar esse evento; um operador, não. O autor do reenvio fica registrado |
| PRD-CA-07 | Após a troca da secret, a antiga funciona por 24 horas e depois deixa de valer |
| PRD-CA-08 | O histórico mostra os últimos 100 envios com resultado, conteúdo, resposta e tempo |
| PRD-CA-09 | Cadastro com URL `http://` é recusado |
| PRD-CA-10 | A revisão de segurança foi concluída antes do deploy |

## 12. Estratégia de testes e validação

| ID | Frente | O que valida |
|---|---|---|
| PRD-TST-01 | Testes ponta a ponta | Da mudança de status à entrega em um endpoint de teste, com falhas, tentativas e reenvio |
| PRD-TST-02 | Testes de integração na API | Cadastro, permissões e erros, no mesmo modelo de `tests/orders.test.ts` |
| PRD-TST-03 | Regressão | O fluxo atual de pedidos continua funcionando |
| PRD-TST-04 | Revisão de segurança | Assinatura e geração de secret, feita pela Sofia |
| PRD-TST-05 | Acompanhamento após o lançamento | Atraso, taxa de falha e volume por cliente, para decidir sobre rate limiting e e-mail |

Os critérios técnicos de aceite estão na [seção 12 do FDD](FDD.md#12-critérios-de-aceite-técnicos).
