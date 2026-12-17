# ADR-010: Migração da infraestrutura da VPS para a AWS

- **Status:** Accepted
- **Date:** 2021-06-07
- **Deciders:** Needs Input (Rafael Lima anuncia a conclusão; as fontes não dizem quem decidiu nem quando)
- **Relations:** relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Desde 2019 a produção rodava numa única VPS contratada por Rafael, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor e deploy por `scripts/deploy.sh` (ata do kickoff; `docs/ARQUITETURA.md`). Em fevereiro de 2020, Rafael tinha dito que não abriria conta na AWS só para ter fila (`contexto/slack/arquitetura.md`, 2020-02-12).

**Needs Input:** o problema que motivou a migração. Nenhuma fonte registra a discussão, os motivos (custo, disponibilidade, escala, operação) nem a data da decisão. A primeira menção é o anúncio da conclusão, em 2021-06-07.

## Opções consideradas

- **Needs Input:** as fontes não registram alternativas, como outro provedor, uma VPS maior ou uma PaaS.

## Decisão

Migrar para a AWS. Em 2021-06-07 Rafael registra: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`). No repositório, a decisão aparece na remoção do script de deploy, do crontab e da configuração do supervisor da VPS (`cad4e26`, 2021-06-08) e no scheduler em contêiner próprio (`d93c79b`, 2021-06-15). Antes disso, `69b2887` (2021-05-11) já preparava a aplicação para rodar atrás de um balanceador. O postmortem de 2022 descreve o estado que resultou: RDS, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache e Sentry, com deploy pela pipeline.

## Consequências

### Positivas

- Banco e Redis passam a ser serviços gerenciados (RDS e ElastiCache), e a aplicação pode ter mais de uma instância (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Para rodar em mais de uma instância, a aplicação precisou parar de guardar estado no disco local: anexos e sessão (ver [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-no-redis.md)).
- O limite de conexões do RDS virou uma preocupação, citada na ata de 2022-05-20.

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2021-06-07), `contexto/atas/2019-04-02-kickoff-tecnico.md` (hospedagem em VPS), `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
- Commits: `69b2887`, `cad4e26`, `d93c79b`.
- Arquivos: `scripts/deploy.sh` (removido em `cad4e26`), `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`.
