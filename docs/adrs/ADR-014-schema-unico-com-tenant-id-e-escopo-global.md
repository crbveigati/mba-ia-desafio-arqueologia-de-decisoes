# ADR-014: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Deciders:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relations:** supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md); depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md); relates to [ADR-009](ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md)

## Contexto e problema

Esta reunião cumpriu a ação "Avaliar o modelo de multi-tenancy" do postmortem do deploy de 2022-04-12. Naquele deploy, o `tenants:migrate` levou 5h30 para passar pelos 380 schemas, e as clínicas cujo schema ainda não tinha sido migrado ficaram com erro 500. Rafael listou os dois problemas que qualquer opção precisava resolver: o tempo de migration cresce com o número de clínicas (380 na época, com previsão de passar de 600 até o fim de 2023), e o deploy passa por um estado misto, com parte das clínicas no schema novo e parte no antigo (`contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`).

## Opções consideradas

1. **(a) Manter um schema por clínica e rodar as migrations em paralelo.** O protótipo de Juliana reduziria o tempo de 5h30 para perto de 50 minutos. Descartada: só reduz o tempo, que continua crescendo, o estado misto continua existindo e o paralelismo é limitado pela carga do banco.
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos, com conexão separada para cada um) e complica o custo e as conexões, num momento em que o limite de conexões do RDS já preocupava.
3. **(c) Schema único com Row Level Security do Postgres.** Descartada porque conflita com o pool de conexões: há risco de uma requisição herdar a variável de sessão da anterior. Além disso, ninguém do time domina RLS. Rafael registrou que a ideia pode ser revisitada no futuro.
4. **(d) Schema único com a coluna `tenant_id` e um escopo global na aplicação.** É a proposta de Rafael e Marcos: a trait `BelongsToTenant`, um middleware que identifica a clínica, o `tenant_id` no payload dos jobs e o fim do `tenants:migrate`.

## Decisão

Opção (d). Segundo a ata, "a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto". Como condição, a unificação só começaria depois que a criptografia de campos ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)) estivesse em produção.

Implementação: escopo global (`396964c`), middleware `IdentificarTenant` (`e75b0d0`), tabelas da clínica no `public` com `tenant_id` (`08fab1a`), comando de cópia dos schemas (`f60eb60`), testes de isolamento (`f61f605`) e remoção do schema por clínica (`827b1b7`, 2022-06-28). Na API, o tenant passou a ser identificado pelo dono do token (`9356b12`). A janela de migração em produção foi concluída num sábado, com as contagens batendo (Slack, 2022-06-27). No HEAD: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php` e `app/Http/Middleware/IdentificarTenant.php`.

## Consequências

### Positivas

- Uma migration só, sem estado misto no deploy (motivo da escolha).
- Menos conexões e metadados, com possibilidade de uma instância de RDS menor. A ata cita isso como efeito colateral, "não foi motivo da escolha".

### Negativas

- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. As mitigações previstas são testes de isolamento e revisão obrigatória desses usos (ata).
- A separação física deixa de existir, o que aumenta o peso dos dados sensíveis. A mitigação é [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md).
- A reescrita do `lembretes:enfileirar` durante a unificação introduziu o bug de fuso de 2022-11-08 (lembretes 3h adiantados), corrigido em `81c9949` (`contexto/slack/geral.md`).

## Divergência entre fontes

- **Ata de 2022-05-20:** o motivo é o deploy (tempo de migration e estado misto). A economia no RDS é citada só como efeito colateral, e Rafael "pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Slack #geral, 2023-10-17:** Helena escreve "a unificação do banco foi pra economizar no RDS", e Thiago confirma que "a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela foi escrita no dia da decisão, pela pessoa que redigiu a reunião, e registra explicitamente que a economia não foi motivo. A mensagem de 2023 é posterior, de memória e para montar um slide. A confirmação de Thiago fala da queda do custo, que é compatível com o efeito colateral, e não do motivo. O `contexto/LEIA-ME.md` avisa que as mensagens de chat "nem sempre" são precisas.

## Evidências

- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
