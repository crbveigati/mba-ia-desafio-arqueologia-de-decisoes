# Decisões arquiteturais da Horalis (ADRs)

Esta pasta é a porta de entrada das decisões arquiteturais da Horalis, reconstruídas em 2026 a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o MADR, com status em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded), data da decisão no formato AAAA-MM-DD e evidências (commits e arquivos). Onde as fontes não respondem, a ADR traz **Needs Input**.

## Lista das ADRs

| Nº | Título | Status | Data |
|----|--------|--------|------|
| 001 | [Monólito Laravel com telas renderizadas no servidor em Blade](ADR-001-monolito-laravel-com-telas-blade.md) | Accepted | 2019-04-02 |
| 002 | [Isolamento dos dados por um schema PostgreSQL por clínica](ADR-002-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Lembretes enviados de forma síncrona pelo comando agendado](ADR-003-lembretes-enviados-de-forma-sincrona-pelo-comando-agendado.md) | Superseded | 2019-06-04 |
| 004 | [Anexos guardados no disco local do servidor](ADR-004-anexos-no-disco-local-do-servidor.md) | Superseded | 2019-06-07 |
| 005 | [Fila no Redis com worker dedicado para os lembretes](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) | Accepted | 2020-02-12 |
| 006 | [Lembretes por SMS através do provedor Twilio](ADR-006-lembretes-por-sms-via-twilio.md) | Accepted | 2020-03-10 |
| 007 | [Interface CanalLembrete para desacoplar o envio do canal](ADR-007-interface-canal-lembrete-para-canais-de-envio.md) | Accepted | 2020-03-10 |
| 008 | [API REST versionada na URL (/api/v1) para o app do paciente](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) | Accepted | 2021-02-17 |
| 009 | [Autenticação do app com tokens opacos do Laravel Sanctum](ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md) | Accepted | 2021-02-17 |
| 010 | [Migração da infraestrutura da VPS para a AWS](ADR-010-migracao-da-infraestrutura-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 011 | [Anexos no S3 com download por URL pré-assinada](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 012 | [Sessões do painel no Redis](ADR-012-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 013 | [Criptografia de CPF e notas clínicas em nível de campo, com hash para busca](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Accepted | 2022-05-04 |
| 014 | [Schema único com tenant_id e escopo global na aplicação](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Accepted | 2022-05-20 |
| 015 | [WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | Accepted | 2023-09-12 |

## Linha do tempo

```mermaid
timeline
    title Decisões da Horalis (2019 a 2025)
    2019 : ADR-001 Monólito Laravel + Blade (04-02)
         : ADR-002 Schema por clínica (04-02)
         : ADR-003 Lembrete síncrono no comando agendado (06-04)
         : ADR-004 Anexos no disco local (06-07)
    2020 : ADR-005 Fila Redis + worker (02-12)
         : ADR-006 SMS via Twilio (03-10)
         : ADR-007 Interface CanalLembrete (03-10)
    2021 : ADR-008 API REST /api/v1 (02-17)
         : ADR-009 Sanctum (02-17)
         : ADR-010 VPS para AWS (06-07)
         : ADR-011 Anexos no S3 (08-10)
         : ADR-012 Sessões no Redis (08-10)
    2022 : ADR-013 Criptografia de campos (05-04)
         : ADR-014 Schema único com tenant_id (05-20)
    2023 : ADR-015 WhatsApp Cloud API + fallback SMS (09-12)
```

Entre 2024 e 2025 o histórico tem só ajustes, correções, testes e infraestrutura de desenvolvimento, sem decisão arquitetural nova que passe pela regra dos 3 Es (veja os candidatos descartados abaixo).

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par).

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel + Blade"]
    ADR002["ADR-002 Schema por clínica (Superseded)"]
    ADR003["ADR-003 Lembrete síncrono (Superseded)"]
    ADR004["ADR-004 Anexos no disco local (Superseded)"]
    ADR005["ADR-005 Fila Redis + worker"]
    ADR006["ADR-006 SMS via Twilio"]
    ADR007["ADR-007 Interface CanalLembrete"]
    ADR008["ADR-008 API REST /api/v1"]
    ADR009["ADR-009 Sanctum"]
    ADR010["ADR-010 VPS para AWS"]
    ADR011["ADR-011 Anexos no S3"]
    ADR012["ADR-012 Sessões no Redis"]
    ADR013["ADR-013 Criptografia de campos"]
    ADR014["ADR-014 Schema único com tenant_id"]
    ADR015["ADR-015 WhatsApp + fallback SMS"]

    ADR014 -- supersedes --> ADR002
    ADR005 -- supersedes --> ADR003
    ADR011 -- supersedes --> ADR004
    ADR015 -- amends --> ADR006
    ADR015 -- depends on --> ADR007
    ADR014 -- depends on --> ADR013
    ADR008 -. relates to .- ADR001
    ADR009 -. relates to .- ADR008
    ADR014 -. relates to .- ADR009
    ADR006 -. relates to .- ADR003
    ADR007 -. relates to .- ADR006
    ADR011 -. relates to .- ADR010
    ADR012 -. relates to .- ADR010
    ADR012 -. relates to .- ADR011
    ADR013 -. relates to .- ADR014
```

As relações "relates to" são declaradas nas duas ADRs de cada par. A relação ADR-013 ↔ ADR-014 aparece como "depends on" na ADR-014 e como "relates to" na ADR-013; no diagrama ela tem as duas setas para deixar os dois rótulos visíveis.

## Candidatos avaliados que não viraram ADR

Critério: pela regra dos 3 Es, uma decisão vira ADR quando é **estrutural** (molda a arquitetura e custa caro desfazer), **evidente** (há registro de que foi decidida, com alternativas ou motivo) e **estável** (ficou em vigor por tempo relevante). Os itens abaixo foram avaliados e ficaram de fora.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Troca do php-cs-fixer pelo Pint e commit de formatação em massa | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Não é **estrutural**: é ferramenta de formatação de código, sem efeito na arquitetura em execução. Cabe em guideline de engenharia, fora do escopo de ADR. |
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Não é **estável**: foi uma prova de conceito de duas semanas, combinada como teste ("ok, mas é teste"), e revertida por inteiro. Nunca chegou a ser uma decisão em vigor. |
| Atualizações de versão do Laravel e do PHP (6, 8, 9 e 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Não é **estrutural**: é manutenção de dependência dentro da escolha já registrada na ADR-001. A API "não mudou nada pra fora" (Slack, 2023-07-05). |
| Ajuste de timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Não é **estrutural**: é calibração de parâmetros da fila decidida na ADR-005, reversível trocando números. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (só apaga `app/Lembretes/Canais/EmailCanal.php`) e `ecca671` | Não é **evidente** como decisão nova: desde `ecca671` (2020) o canal padrão era o SMS, e desde `16d93d2` (2023) a cadeia só tem WhatsApp e SMS. O commit remove código morto, consequência das ADR-006 e ADR-015. |
| Correção dos lembretes 3h adiantados (fuso horário) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Não é **estrutural**: é correção de bug (o "agora" calculado no fuso de cada clínica), sem alternativa arquitetural discutida. Fica como consequência negativa na ADR-014. |
| Trocas de versão do Postgres e do Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | Não é **estrutural**: atualização de versão dentro das escolhas existentes, sem discussão de alternativa. |
| Evento de mudança de status com listeners (log e lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é **evidente**: não há registro de decisão, alternativas ou motivo. É um padrão de implementação local do Laravel dentro do monólito. |
| Convenções de time: nome de branch e janelas sem deploy (sexta, fim de ano) | `contexto/slack/arquitetura.md` (2021-07-14, 2020-11-27), `contexto/slack/geral.md` (2022-12-15, 2024-12-13) | Não é **estrutural**: são processo e convenção de trabalho, não arquitetura do sistema. |
| Entrypoint que espera o Postgres e roda migrate/seed no ambiente de dev | `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | Não é **estrutural**: conveniência do ambiente de desenvolvimento. Não muda a arquitetura de produção. |

## Artefatos

Só os arquivos `ADR-NNN-*.md` desta pasta são ADRs. As relações acima foram conferidas contra a linha "Relations" de cada ADR.
