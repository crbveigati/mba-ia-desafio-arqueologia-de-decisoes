# ADR-002: Isolamento dos dados por um schema PostgreSQL por clínica

- **Status:** Superseded
- **Date:** 2019-04-02
- **Deciders:** Rafael Lima, Juliana Prado, Helena Duarte (com orientação do advogado da empresa)
- **Relations:** superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra (ata do kickoff, seção 3).

## Opções consideradas

1. Um schema por clínica no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada schema.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata do kickoff). A implementação veio em maio de 2019: o middleware `DefinirSchemaTenant`, que troca o `search_path` (`7a4da6a`), o comando `tenants:migrate` (`797ec44`) e o comando `tenants:criar` (`47031f4`). O `docs/ARQUITETURA.md` descreve o desenho: o schema `public` guarda `tenants` e `users`, e cada clínica tem um schema com as tabelas do dia a dia.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica, que era o objetivo declarado (ata do kickoff; `docs/ARQUITETURA.md`).

### Negativas

- Rafael já anotou na ata que seria preciso rodar as migrations em todos os schemas e criar um schema para cada clínica nova.
- O tempo de migration cresce com o número de clínicas. No deploy de 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas ainda não migradas receberam erro 500 (`docs/postmortems/2022-04-12-deploy-travado.md`). Esse incidente levou à substituição por [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).

## Evidências

- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"), `contexto/slack/arquitetura.md` (2019-05-14), `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`; removido em `827b1b7`.
- Arquivos (removidos hoje, mas presentes no histórico): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.
