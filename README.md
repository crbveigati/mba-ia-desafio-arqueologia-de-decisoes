# Horalis: arqueologia de decisões

Entrega do desafio "Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA" (MBA Full Cycle, módulo Design Docs com IA). O enunciado original está no README do repositório base, no commit [`683762f`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

O objetivo foi reconstruir, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, sem inventar nada. O que as fontes não respondem está marcado como **Needs Input**.

## Onde está cada parte e ordem sugerida de leitura

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das 15 ADRs, linha do tempo, grafo de relações (Mermaid) e os 10 candidatos avaliados que não viraram ADR, com a justificativa pela regra dos 3 Es.
2. **[docs/adrs/](docs/adrs/)**: as ADRs `ADR-001` a `ADR-015`, em MADR, em ordem cronológica. Para entender o arco principal, leia na ordem: 002 → 014 (tenancy), 003 → 005 → 006/007 → 015 (lembretes) e 004 → 010 → 011/012 (infraestrutura).
3. **[docs/HLD.md](docs/HLD.md)**: a Horalis como está no HEAD, com links para as ADRs vigentes e a seção de riscos.
4. **[docs/c4/](docs/c4/)**: `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação Laravel), todos do estado atual.
5. Este README: como o trabalho foi feito.

Para validar os diagramas: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` (termina com código 0).

## Ferramentas de IA usadas e o papel de cada uma

- **Grok Bot (agente de IA)**, numa máquina Linux com terminal, git, Python e Java. Foi a única ferramenta de IA usada. O agente:
  - leu os rastros e o `git log` completo (clone sem `--depth`), além do `git show --stat` dos commits-chave e dos arquivos do HEAD;
  - montou o mapeamento de decisões candidatas e redigiu as ADRs, o índice, o HLD e os diagramas;
  - escreveu e rodou um script de verificação de evidências e o `-checkonly` do PlantUML.
- **Ferramentas comuns (não IA)**: `git` (log, show, cat-file), `grep` e `sed`, um script Python que extrai e confere cada hash e caminho citado, e PlantUML 1.2026.10 com a biblioteca C4 embutida (`!include <C4/...>`).
- Os plugins de ADR e C4 do professor (claude-mkt-place) **não** foram instalados, porque eles rodam no Claude Code e o trabalho foi feito em outro agente. O formato pedido no enunciado foi seguido direto: MADR, status em inglês, data AAAA-MM-DD, hashes citados e **Needs Input** em inglês. Isso evita os desvios que o enunciado aponta no gerador de ADRs. O C4 partiu do código e do `docker-compose.yml` do HEAD, e não de um FDD, que o repositório não tem.
- O Carlos conduziu: definiu o escopo e as regras (só tocar `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`; nunca inventar hash ou caminho; Needs Input onde faltar o porquê) e revisou a entrega.

## Como o trabalho foi organizado

1. **Rastros primeiro, na ordem do `contexto/LEIA-ME.md`.** Ele avisa que o material é incompleto e que "as pessoas falam de memória". Depois vieram a ata do kickoff (2019-04-02), o `docs/ARQUITETURA.md` (2019), o postmortem de 2022-04-12, o e-mail da DPO (2022-05-03), a ata de multi-tenancy (2022-05-20) e os dois canais do Slack.
2. **Histórico do git completo**: `git log --reverse --date=short` com os 163 commits, de 2019-04-01 a 2026-11-26. Cada discussão dos rastros foi cruzada com os commits que a implementam, por data e por arquivo (`git show --stat`).
3. **Mapeamento de candidatos.** Cada candidato foi classificado pela regra dos 3 Es (estrutural, evidente, estável). Os aprovados viraram as 15 ADRs; os reprovados foram para a lista do índice. Para cada ADR ficaram anotadas a data da decisão (commit ou rastro citado), as relações (supersedes, amends, depends on, relates to), as lacunas (Needs Input) e as divergências entre fontes.
4. **Redação das ADRs** em ordem cronológica, cada uma com contexto, opções consideradas, decisão, consequências positivas e negativas e evidências.
5. **Verificação das evidências** com um script que extrai de cada ADR todo hash e todo caminho entre crases e roda `git cat-file -e <hash>` e `git log main --oneline -- <caminho>`. Os caminhos que falharam foram corrigidos (detalhes abaixo).
6. **HLD e C4 do HEAD**, conferidos em `docker-compose.yml`, `routes/`, `app/`, `config/` e `database/migrations/`. O `-checkonly` do PlantUML rodou logo no primeiro diagrama e de novo a cada ajuste.
7. **Índice e README** por último, com o diagrama Mermaid conferido contra a linha "Relations" de cada ADR.

## Prompts usados

Prompt de condução, adaptado do pedido do Carlos ao agente:

```text
Resolva o desafio "Arqueologia de Decisões" no fork crbveigati/mba-ia-desafio-arqueologia-de-decisoes.
Clone completo (sem --depth). Só mexa em docs/adrs/, docs/HLD.md, docs/c4/ e README.md.
Nunca faça rebase, squash ou force push; o histórico do base precisa continuar ancestral da main.
Todo hash e caminho citado precisa existir (confira com git cat-file -e e git log main -- caminho).
Marque Needs Input onde as fontes não dizem o porquê e registre divergências entre fontes.
Entre 8 e 16 ADRs em MADR, status em inglês, datas AAAA-MM-DD. Índice com grafo Mermaid e pelo
menos 4 candidatos rejeitados pela regra dos 3 Es. HLD e C4 (c1, c2, c3 com C4-PlantUML) do HEAD,
compilando com plantuml -checkonly. Nunca invente fatos.
```

Prompt de investigação, aplicado a cada candidato a ADR:

```text
Para o candidato <decisão>:
1. Qual é o primeiro registro dele nas fontes (discussão em contexto/ ou commit, o que vier antes)
   e qual é o último commit que o implementa? Dê o hash e a data de cada um.
2. Quais trechos dos rastros dizem POR QUE ele foi decidido e QUAIS alternativas foram avaliadas?
   Cite o arquivo e a data da mensagem. Se não houver trecho, responda "Needs Input" e diga
   o que falta saber; não proponha um motivo plausível.
3. Alguma fonte dá um motivo diferente? Se sim, qual fonte é mais confiável (data, autor,
   proximidade da decisão) e por quê?
4. Ele passa nos 3 Es (estrutural, evidente, estável)? Se falhar em algum, vai para a lista de
   descartados com a evidência.
5. Ele substitui, emenda ou depende de outra decisão já mapeada?
```

Prompt de verificação do estado atual, usado no HLD e no C4:

```text
Liste só o que existe no HEAD: serviços do docker-compose.yml, rotas de routes/web.php e
routes/api.php, comandos em app/Console/Commands, canais em config/lembretes.php, drivers de
sessão, fila e disco. Para cada item do docs/ARQUITETURA.md, diga se ainda existe no HEAD e qual
commit o removeu ou substituiu.
```

## Erros da IA que foram pegos

1. **Remoção do canal de e-mail tratada como decisão nova.** No mapeamento inicial, o agente anotou o commit `5b4aca3` ("remove canal de e-mail dos lembretes", 2023-12-05) como candidato a ADR com Needs Input, supondo que o e-mail ainda fazia parte da cadeia de envio até ali. **Evidência:** `git show ecca671` mostra que, em 2020-03-16, o padrão de `LEMBRETES_CANAL` já tinha passado de `email` para `sms`, e `config/lembretes.php` desde `16d93d2` define `'canais' => ['whatsapp', 'sms']`. O commit de 2023 só apaga código morto. **Correção:** o item saiu das ADRs e entrou na lista de descartados do índice (falha no "evidente"), como consequência das ADR-006 e ADR-015.
2. **MinIO no S3 local, tirado do Slack.** Ao ler o `#arquitetura` de 2021-08-10 ("o disco s3 (minio no compose de dev)"), o agente anotou MinIO como o S3 local para o C2 e o HLD. **Evidência:** o `docker-compose.yml` do HEAD usa a imagem adobe/s3mock, a troca veio em `23ac85a` (2025-07-08), e MinIO só aparece em `72295a3`. **Correção:** o C2 e o HLD mostram o S3 local como s3mock, e a ADR-011 registra a mudança.
3. **Caminhos citados que não existem no repositório.** O primeiro rascunho das ADR-004, ADR-009 e ADR-011 citava entre crases `storage/app/anexos`, tymon/jwt-auth e adobe/s3mock como se fossem caminhos. **Evidência:** o script de verificação acusou os três: `git log main --oneline -- storage/app/anexos` volta vazio, porque o diretório nunca foi versionado, e os outros dois são nomes de pacote ou imagem. **Correção:** viraram texto comum, com a nota de que o diretório é citado no `docs/ARQUITETURA.md`. A nova rodada do script terminou sem pendências.
4. **Data enganosa da migration do Sanctum.** O nome `2019_12_14_000001_create_personal_access_tokens_table.php` sugere tokens em 2019, o que contradiria a decisão de 2021. **Evidência:** `git log` mostra que o arquivo entrou em `4381c6b` (2021-03-02, "instala sanctum"); o prefixo é o nome padrão do pacote. **Correção:** a ADR-009 usa a data do Slack (2021-02-17) e explica o prefixo.
5. **Motivo da unificação do banco.** Uma leitura rápida do `#geral` (2023-10-17: "a unificação do banco foi pra economizar no RDS") levaria a registrar a economia como motivo. **Evidência:** a ata de 2022-05-20 diz o contrário ("Não foi motivo da escolha"; "o motivo é o deploy"). **Correção:** a ADR-014 registra a divergência e adota a ata, com a justificativa.

## Verificações feitas

- `git merge-base --is-ancestor 683762f main` → código 0 (o histórico do base está intacto; só há commits novos por cima).
- `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` → vazio.
- Todos os hashes citados nas ADRs, no índice e no HLD passam em `git cat-file -e`, e todos os caminhos citados existem no HEAD ou em `git log main -- <caminho>`.
- `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` → código 0 (PlantUML 1.2026.10).
