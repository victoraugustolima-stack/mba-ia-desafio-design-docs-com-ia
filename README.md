# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Entrega do desafio do módulo **Design Docs com IA**. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um Order Management System (OMS) decidiu, em uma reunião de cerca de 55 minutos, construir um sistema de webhooks para avisar clientes B2B quando o status de um pedido muda. O único registro foi a transcrição da call. A tarefa é transformar essa conversa, junto com o código existente, em documentação que permita ao time começar a implementar: PRD, RFC, FDD, ADRs e um tracker que liga cada item à sua origem.

A dificuldade não está em resumir a reunião, e sim em separar o que foi decidido do que foi descartado, adiado ou apenas sugerido, perceber o que ficou sem resposta e conferir se as decisões funcionam no código real. Nada em `src/`, `prisma/` ou `tests/` foi alterado.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code (Claude Opus 5.5)** | Leitura da transcrição e do código, redação dos documentos e aplicação das correções |
| **Subagentes do Claude Code** | Duas revisões críticas independentes, sem acesso ao raciocínio de quem escreveu: uma contra a transcrição, outra simulando a implementação |

Como apoio, sem IA: contêineres Docker com MySQL 8.0 e Node 20, para testar os trechos de código do FDD, e um script Python, para conferir a rastreabilidade.

## Workflow adotado

1. **Contextualização.** Leitura completa da transcrição e do código antes de escrever qualquer documento.
2. **Prova de conceito descartável.** Os pontos de desenho que dependiam do comportamento real do projeto foram testados em uma cópia fora deste repositório.
3. **ADRs**, como esqueleto das decisões.
4. **RFC**, com a proposta, as alternativas e as questões em aberto.
5. **FDD**, com a regra de marcar com ◆ tudo que a reunião não decidiu.
6. **PRD**, consolidando a visão de produto.
7. **Tracker**, com checagem automática: todo ID dos documentos tem linha, todo par horário e falante existe na transcrição, todo arquivo citado existe.
8. **Duas revisões independentes**, em paralelo.
9. **Correções**, nova rodada da prova de conceito e nova checagem do tracker.
10. **README** e revisão final pela lista de critérios de aceite.

## Prompts customizados

O pedido inicial foi o próprio enunciado do desafio. Os dois prompts abaixo foram escritos para a etapa de revisão e são os que mais mudaram o resultado.

### Prompt 1: auditoria contra alucinação

A instrução central é formar a própria lista **antes** de ler os documentos. Assim o revisor não herda a interpretação de quem escreveu.

```text
Você é auditor de rastreabilidade. SOMENTE LEITURA: não altere nenhum arquivo.

Leia TRANSCRICAO.md inteira primeiro e forme sua própria lista de decisões, requisitos,
itens descartados e itens adiados ANTES de abrir os documentos. Depois leia docs/PRD.md,
docs/RFC.md, docs/FDD.md, docs/adrs/*.md e docs/TRACKER.md e procure refutar cada afirmação:

1. Afirmação que a transcrição ou o código não sustenta, ou que os contradiz (números, nomes,
   quem disse, o que foi decidido vs. sugerido vs. adiado). Abra os arquivos de src/, prisma/
   e tests/ citados para conferir o que se diz deles.
2. Item descartado ou adiado na reunião que aparece como requisito.
3. Decisão ou requisito da sua lista que não aparece em nenhum documento.
4. Linha do TRACKER cuja localização existe, mas a fala ou o arquivo citado NÃO sustenta o
   conteúdo resumido. Confira todas as linhas, não uma amostra.
5. Extrapolação apresentada como decisão da reunião. No FDD, o símbolo ◆ marca detalhamento
   proposto: aponte o que deveria ter a marca e não tem.
6. Contradição ou duplicação indevida entre documentos.

Não elogie nem resuma. Responda com lista ordenada por gravidade: arquivo e trecho, o que está
errado, evidência (horário e falante, ou arquivo:linha) e correção sugerida. Se uma categoria
não tiver achados, diga isso. Não invente achados para preencher a lista.
```

### Prompt 2: teste de acionabilidade do FDD

Em vez de perguntar se o FDD "está bom", coloca a IA no lugar de quem vai usá-lo.

```text
Você é um engenheiro pleno que vai implementar a feature descrita em docs/FDD.md amanhã cedo,
sem poder perguntar nada a ninguém. SOMENTE LEITURA: não altere nenhum arquivo.

Leia docs/FDD.md, depois docs/adrs/*.md e docs/RFC.md, e o código em src/, prisma/ e tests/.
Simule a implementação arquivo por arquivo, contra o código real, e relate:

1. Pontos em que você travaria ou teria de adivinhar.
2. Instruções que não funcionariam no código como ele é (tipos, imports, ordem de middlewares,
   comportamento do Prisma 5.22, MySQL 8, Zod 3.23, Express 4, Node 20). Atenção especial a
   concorrência, transações, queda do worker, remoção e inativação de webhook durante o envio,
   rotação de secret e replay.
3. Inconsistências internas entre fluxo, modelo de dados, contratos, matriz de erros e
   critérios de aceite.
4. Critérios de aceite que não dá para testar como escritos.
5. Trechos do RFC que descem a detalhe que deveria estar só no FDD, ou vice-versa.

Não elogie nem resuma o documento. Lista ordenada por gravidade, cada item com seção ou ID,
problema concreto, cenário em que falha e correção mínima sugerida. Distinga o que você
verificou no código do que é suspeita. Não invente achados para preencher a lista.
```

## Iterações e ajustes

Foram **três ciclos principais**: redação apoiada na prova de conceito, revisão independente, e correção com nova prova.

### Ciclo 1: o que a conferência com o código revelou

- **A conta das tentativas não fechava.** A reunião decidiu "5 tentativas" e cinco intervalos, mas "quase 15 horas" só se confirma com 1 envio e 5 retentativas. Em vez de escolher em silêncio, a leitura foi explicada no ADR-003 e virou a questão RFC-QA-05.
- **O papel `ADMIN` não protege nada hoje.** A reunião exigiu `ADMIN` no replay, mas `POST /auth/register` é público e aceita `role: "ADMIN"`. Virou RFC-QA-02 e risco no PRD e no FDD.
- **O código de erro pedido não sairia.** O middleware transforma todo erro do Zod em `VALIDATION_ERROR`, então `WEBHOOK_INVALID_URL` nunca apareceria. O FDD descreve como resolver sem mexer no middleware.

### Ciclo 2: o que a IA errou e as revisões pegaram

- **Reenvio infinito.** Na primeira versão do FDD, um evento que quebrasse o worker voltaria à fila a cada ciclo, sem contar tentativa e sem nunca chegar à DLQ. A contagem passou a subir na reserva do evento.
- **Remover um webhook podia derrubar uma mudança de status.** A leitura comum dos assinantes usava dados antigos da transação e violava a chave estrangeira. Passou a usar `FOR SHARE`.
- **Replays e rotações simultâneos.** Dois replays do mesmo item eram aceitos, e duas rotações podiam entregar uma secret que nunca valeria. Ambos passaram a usar atualização condicional.
- **Garantia falsa.** Os documentos diziam que todo evento termina entregue ou na DLQ, mas o próprio FDD apagava pendentes no `DELETE`. A exceção foi declarada.
- **Proposta vestida de decisão.** Vários itens do FDD não tinham a marca ◆, e algumas linhas do tracker citavam falas reais que não sustentavam o resumo. A checagem automática não pega esse erro, pois a fala existe. Só a leitura crítica pega.
- **Critérios impossíveis de testar.** Um deles exigia esperar 14 horas e 36 minutos. Foram reescritos.

### Ciclo 3: prova das correções

O desenho corrigido foi testado de novo na cópia descartável: 34 testes passando, sendo 15 do projeto original e 19 novos. O que foi e o que não foi coberto está no fim do [FDD](docs/FDD.md#verificação-feita-durante-a-redação).

## Como navegar a entrega

| Ordem | Documento | Para quê |
|---|---|---|
| 1 | [docs/PRD.md](docs/PRD.md) | Entender o problema, o escopo e as metas |
| 2 | [docs/RFC.md](docs/RFC.md) | Ver a proposta, as alternativas e o que falta decidir |
| 3 | [docs/adrs/](docs/adrs/README.md) | Entender o porquê de cada decisão (7 ADRs) |
| 4 | [docs/FDD.md](docs/FDD.md) | Implementar |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | Conferir a origem de qualquer item |

A fonte primária é a [TRANSCRICAO.md](TRANSCRICAO.md). Quem tiver pouco tempo pode ler o RFC e a seção 14 do FDD, que reúnem o que ainda precisa de decisão.
