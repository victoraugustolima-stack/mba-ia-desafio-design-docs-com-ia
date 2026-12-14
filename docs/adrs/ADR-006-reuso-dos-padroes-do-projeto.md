# ADR-006: Reuso dos padrões existentes do projeto

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Larissa, Bruno, Diego, Sofia
- **Origem:** `TRANSCRICAO.md` [09:27]–[09:30], [09:36], [09:51]

## Contexto

O OMS tem convenções consistentes, e a feature poderia introduzir bibliotecas ou estruturas próprias. O time quer que webhooks seja um módulo igual aos outros.

## Decisão

Reusar ao máximo o que já existe:

| Padrão | Referência no código | Uso em webhooks |
|---|---|---|
| Módulo por domínio (controller, service, repository, routes, schemas) | `src/modules/customers/`, `src/modules/orders/` | `src/modules/webhooks/` |
| Hierarquia de erros sobre `AppError` | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Classes novas com códigos de prefixo `WEBHOOK_` |
| Tratamento central de erros | `src/middlewares/error.middleware.ts` | Sem alteração |
| Validação com Zod | `src/middlewares/validate.middleware.ts` | Schemas do módulo |
| Autenticação e papéis | `authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts` | `requireRole('ADMIN')` no replay |
| Logger Pino | `src/shared/logger/index.ts` | API e worker |
| UUID como chave primária | `prisma/schema.prisma` | Todas as tabelas novas |

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-006-ALT-01 | Id autoincremental na outbox | Levantada por Diego ao fim da call. "Tudo é uuid" no projeto ([09:51] Larissa). |
| ADR-006-ALT-02 | Introduzir ferramentas novas para log e erros do módulo | Alternativa plausível, rejeitada de saída: "não vamos botar nada novo" ([09:29] Bruno, sobre o logger) e "reuso máximo do que já existe" ([09:30] Larissa). |

## Consequências

**Positivas**

- Curva de aprendizado pequena e revisão de código mais simples.
- Respostas de erro no mesmo formato `{ error: { code, message, details } }` do restante da API.

**Negativas** (observadas ao conferir o código)

- **ADR-006-TR-01:** `NotFoundError` e `ValidationError` têm código fixo (`NOT_FOUND`, `VALIDATION_ERROR`). Para emitir `WEBHOOK_NOT_FOUND`, é preciso estender `AppError` diretamente.
- **ADR-006-TR-02:** a lista de campos mascarados do logger não inclui `secret`. O reuso só é seguro se essa lista for ampliada.
- **ADR-006-TR-03:** o projeto não tem biblioteca de métricas nem de tracing. A observabilidade se apoia em logs estruturados e consultas ao banco.

**Trade-off:** herdamos também as limitações dos padrões atuais em troca de consistência e velocidade.
