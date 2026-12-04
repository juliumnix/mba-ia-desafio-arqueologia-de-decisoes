# Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA

A Horalis é um SaaS de agendamento para clínicas, no ar desde 2019. Este repositório é o fork de entrega do desafio de reconstruir as decisões arquiteturais da Horalis — o que foi decidido, por quê, com que alternativas e com que consequências — a partir do código, do histórico do git e dos rastros incompletos que sobraram depois que quem tomou as decisões saiu da empresa.

O enunciado original está em: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes

## Onde está cada parte da entrega

Leia nesta ordem:

1. **`docs/adrs/README.md`** — porta de entrada das decisões: linha do tempo, diagrama Mermaid das relações e os candidatos avaliados que não viraram ADR.
2. **`docs/adrs/ADR-001-...` a `ADR-013-...`** — as 13 ADRs reconstruídas, em ordem cronológica, no formato MADR.
3. **`docs/HLD.md`** — o retrato da Horalis como ela está hoje, no HEAD.
4. **`docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`** — diagramas C4 dos níveis 1, 2 e 3, do sistema de hoje.
5. **Este `README.md`** — como o trabalho foi conduzido.

Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e deste `README.md` foi alterado em relação ao repositório base. O histórico do base está intacto; os commits desta entrega entram por cima dele.

## Ferramentas de IA usadas

| Ferramenta | Papel |
|---|---|
| Muse (Mestre), como coordenador | Conduziu a investigação, leu as fontes, escreveu as ADRs, o HLD, os diagramas C4 e este README, e validou os diagramas. Nenhuma afirmação foi aceita sem uma fonte citada. |
| API pública do GitHub | Levantamento do histórico de commits (datas, mensagens e hashes completos), usado como evidência das ADRs. Não foi usada para inventar decisões: cada hash citado existe no fork. |
| PlantUML 1.2025.7 + OpenJDK 21 | Validação dos diagramas C4 com o mesmo comando do avaliador: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`. |

Nenhuma chave de API foi necessária para este trabalho.

## Como organizei o trabalho

1. **Li o enunciado completo** no `README.md` original, antes de qualquer outra coisa, e anotei os critérios de aceite: 8 a 16 ADRs, evidência por commit e arquivo, Needs Input onde as fontes não respondem, divergência registrada onde as fontes discordam, HLD, C4 e este README.
2. **Li os rastros primeiro:** `docs/ARQUITETURA.md` (2019), `contexto/LEIA-ME.md`, as duas atas, o e-mail da DPO, o postmortem de 2022 e os dois canais de Slack exportados. Foi aí que apareceram os motivos — e as divergências.
3. **Levantei o histórico do git** pela API do GitHub (163 commits, de 2019-04-01 a 2026-11-26, os últimos dois só com o enunciado e os exports). Cruzei cada decisão candidata com um commit e um arquivo existentes.
4. **Mapeei as decisões e descartei os falsos candidatos** (ver `docs/adrs/README.md`): o que era funcionalidade, ajuste operacional, correção de bug ou experimento revertido não virou ADR.
5. **Escrevi as 13 ADRs** em ordem cronológica, cada uma com status, data sustentada por commit ou rastro, contexto, opções, decisão, consequências e evidências.
6. **Escrevi o HLD e os diagramas C4** a partir do HEAD, conferindo cada componente, container e relação no código atual — não no documento de 2019.
7. **Validei os diagramas** com o `-checkonly` do PlantUML assim que ficaram prontos, e revisei cada hash e caminho citado antes de enviar.

## Prompts que escrevi ou adaptei

Prompt usado para levantar o histórico com evidências, em vez de confiar na memória da IA:

```
Liste todos os commits do repositório base pela API do GitHub,
em ordem cronológica inversa, com hash completo, data e mensagem.
Não resuma as mensagens: preciso dos hashes exatos para citar
como evidência nas ADRs.
```

Prompt usado para checar cada decisão candidata contra as fontes, antes de escrever a ADR:

```
Para cada decisão candidata, diga: (1) qual é a fonte do motivo
— ata, e-mail, Slack, postmortem ou documento — com data;
(2) qual commit a implementa, com hash e data; (3) qual arquivo
do HEAD prova que ela ainda existe ou que foi substituída.
Se alguma dessas três coisas não existir, marque Needs Input
em vez de inventar.
```

## Erros da IA que eu peguei

### Erro 1 — A stack estava errada: "Java Spring Boot"

**O que a IA afirmou:** um resumo anterior deste desafio dizia que o repositório era "um monólito legado Java Spring Boot".

**A evidência que denunciou o erro:** o `composer.json` na raiz, lido antes de escrever qualquer ADR, diz `"php": "^8.2"` e `"laravel/framework": "^10.10"`, e o próprio enunciado original diz "um monólito em PHP 8.2 com Laravel 10". Não há nenhum arquivo Java no repositório.

**A correção:** descartei o resumo anterior e reconstruí tudo a partir do código e do enunciado reais. Se eu tivesse seguido o resumo, todas as ADRs teriam citado arquivos que não existem e o critério de evidências reprovaria a entrega.

### Erro 2 — O repositório base estava errado: "mba-ia-desafio-postmortem"

**O que a IA afirmou:** um relatório anterior dizia que o repositório base deste desafio era `devfullcycle/mba-ia-desafio-postmortem`.

**A evidência que denunciou o erro:** a API do GitHub respondeu `404 Not Found` para esse repositório, e a busca na organização não encontrou nenhum repositório com "postmortem". O repositório correto, confirmado na página do desafio na plataforma Full Cycle e na API (HTTP 200), é `devfullcycle/mba-ia-desafio-arqueologia-de-decisoes`.

**A correção:** recomecei a partir do repositório correto e do seu fork, e conferi cada link de base dos cinco desafios pendentes direto nas páginas dos enunciados antes de continuar — foi assim que apareceu também o erro da Catraca, que não era catraca de academia e sim venda de ingressos.

## O que este trabalho não faz

- Não registra decisões novas nem a minha opinião sobre as antigas. Riscos e problemas que enxerguei vão para a seção de riscos do HLD.
- Não corrige código, configuração ou testes, mesmo onde encontrei problemas.
- Não inventa motivos: onde as fontes não respondem, a ADR traz **Needs Input**; onde as fontes divergem, a ADR registra a divergência e diz qual fonte adotou e por quê — o caso mais claro é o motivo da unificação do banco (ADR-011), em que a ata de 2022 e uma mensagem de Slack de 2023 discordam.
