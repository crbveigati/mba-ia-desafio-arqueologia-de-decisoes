# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Date:** 2021-08-10
- **Deciders:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relations:** relates to [ADR-010](ADR-010-migracao-da-infraestrutura-da-vps-para-a-aws.md), [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

No mesmo dia do problema dos anexos ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)), houve reclamações de "gente sendo deslogada do nada". Juliana explicou que a sessão também ficava em arquivo, em `storage/framework/sessions`: quem trocava de instância perdia a sessão (`contexto/slack/arquitetura.md`, 2021-08-10). A sessão em arquivo era a descrita no `docs/ARQUITETURA.md` ("A sessão é a padrão do Laravel, em arquivo").

## Opções consideradas

1. Manter a sessão em arquivo, com uma única instância.
2. Sessão no Redis, usando a conexão que já existia no ElastiCache.

**Needs Input:** as fontes não registram outras alternativas, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Opção 2. Rafael: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe". Implementada em `4e96d46` (2021-08-17). No HEAD, `config/session.php` tem o padrão `redis`, e o `.env.example` traz `SESSION_DRIVER=redis`.

## Consequências

### Positivas

- A aplicação pode rodar em mais de uma instância sem deslogar os usuários. As duas instâncias voltaram ao balanceador em 2021-08-18 (Slack).
- Reaproveita o Redis já operado para a fila (ver [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).

### Negativas

- O Redis passa a concentrar fila, cache e sessão. O postmortem de 2022 o lista como "Redis gerenciado (ElastiCache) para fila e sessões". **Needs Input:** as fontes não discutem o impacto de uma falha do Redis sobre as sessões.

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), `docs/ARQUITETURA.md` (seção "Autenticação"), `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commit: `4e96d46`.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
