# ADR-009: Autenticação do app com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Deciders:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relations:** relates to [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md), [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

A API do app do paciente ([ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)) precisava autenticar pacientes. Um paciente pode perder o celular, e uma clínica pode bloquear um paciente, então era preciso conseguir revogar o acesso (`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. JWT com o pacote tymon/jwt-auth, proposto por Beatriz, que já usava essa biblioteca no emprego anterior.
2. JWT com blacklist no cache, ou token curto com refresh, que Beatriz sugeriu para resolver a revogação.
3. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Opção 3, com um token por dispositivo. Juliana: "jwt stateless é chato de revogar". Rafael: com blacklist ou refresh, "a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha". Beatriz concordou e acrescentou que o Sanctum "é oficial do laravel, menos uma dependência de terceiro".

Implementação: `4381c6b` instala o Sanctum e cria a tabela `personal_access_tokens`; `e75f608` faz o login do paciente por token. Um detalhe mudou depois. Em 2021 a tabela de tokens ficava no schema da clínica, e o app mandava o slug da clínica no login e no cabeçalho `X-Clinica` (Slack, 2021-02-18). Com o schema único ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), o tenant passou a ser identificado pelo dono do token (`9356b12`, que remove `IdentificarTenantPorCabecalho`).

## Consequências

### Positivas

- Revogar um dispositivo é apagar uma linha (motivo declarado).
- Uma dependência de terceiros a menos.

### Negativas

- Cada requisição da API consulta o token no banco. **Needs Input:** as fontes não discutem esse custo.

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
- Commits: `4381c6b`, `e75f608`, `9356b12`.
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`. O prefixo 2019 é o nome padrão da migration do Sanctum; o arquivo entrou em `4381c6b`, em 2021.
