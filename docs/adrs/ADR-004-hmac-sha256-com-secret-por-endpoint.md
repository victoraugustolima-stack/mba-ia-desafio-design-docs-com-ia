# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint

- **Status:** Aceito
- **Data do registro:** 2026-12-13
- **Decisores:** Sofia, Larissa, Bruno, Diego
- **Origem:** `TRANSCRICAO.md` [09:19]–[09:23], [09:44], [09:46]

## Contexto

Os webhooks levam dados de pedidos para fora da nossa infraestrutura. O cliente precisa confirmar que a requisição partiu de nós e que o corpo não foi adulterado. Há histórico de cliente que vazou secret em log da própria aplicação, então vazamento é um cenário esperado.

## Decisão

- Assinar o **corpo da requisição** com **HMAC-SHA256** e enviar o resultado no header `X-Signature`.
- Cada endpoint de webhook tem **secret própria**, gerada por nós e devolvida na criação.
- A secret é **rotacionável pela API**. Após a rotação, a anterior continua válida por **24 horas** em paralelo e depois expira.
- A revisão de segurança da Sofia sobre HMAC e geração de secret, com pelo menos dois dias úteis, é condição para o deploy.

## Alternativas Consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| ADR-004-ALT-01 | Secret global da plataforma | "Se vaza uma, vaza tudo" ([09:21] Sofia): um único vazamento comprometeria todos os clientes. |
| ADR-004-ALT-02 | Rotação com troca imediata, sem período de convivência | Não foi defendida por ninguém; é o contraponto natural ao grace period. Quebraria a validação do cliente até ele atualizar os próprios sistemas. |

## Consequências

**Positivas**

- Autenticidade e integridade verificáveis com bibliotecas comuns em qualquer linguagem.
- O vazamento de uma secret fica restrito a um endpoint.
- A rotação não exige janela de manutenção.

**Negativas**

- **ADR-004-TR-01:** HMAC é simétrico, então precisamos recuperar a secret para assinar. Não é possível guardar só um hash, como se faz com senhas em `src/modules/auth/auth.service.ts`. A proteção em repouso não foi discutida e vai para a revisão de segurança (RFC-QA-06).
- **ADR-004-TR-02:** em caso de vazamento, o grace period também mantém a secret vazada válida por 24 horas.
- **ADR-004-TR-03:** a assinatura cobre só o corpo. O header `X-Timestamp` não é autenticado, portanto, sozinho, não impede o reenvio malicioso de uma mensagem capturada (RFC-QA-06).

**Trade-off:** priorizamos a facilidade de adoção pelo cliente e a continuidade durante a rotação, aceitando a guarda de segredos recuperáveis e uma janela de 24 horas após a troca.
