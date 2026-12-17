# ADR-008: API REST versionada na URL (/api/v1) para o app do paciente

- **Status:** Accepted
- **Date:** 2021-02-17
- **Deciders:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- **Relations:** relates to [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md), [ADR-009](ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md)

## Contexto e problema

Em 2021-02-17 Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade" e não havia API. Rafael definiu que "a api mora no mesmo monolito, em routes/api.php" (`contexto/slack/arquitetura.md`).

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`).
2. Versão no cabeçalho, que Marcos levantou como mais "correta".
3. GraphQL: o `docs/ARQUITETURA.md` de 2019 trazia, em "Próximos passos", "App do paciente em React Native, consumindo uma API GraphQL". **Needs Input:** nenhuma fonte registra se o GraphQL chegou a ser discutido nem por que foi abandonado. A conversa de 2021 já começa em REST.

## Decisão

Opção 1. Os motivos de Beatriz: num app de loja não dá para forçar atualização, e há paciente que fica meses com a versão velha instalada. Então o contrato não pode quebrar; se mudar muito, vira `/api/v2` e a v1 continua viva até as pessoas atualizarem. A versão na URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url". Rafael fechou: "vai de URL. simples". A decisão ficou registrada como "REST, /api/v1, Sanctum com um token por dispositivo". A parte de autenticação está em [ADR-009](ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md).

A implementação é de março de 2021 (`4381c6b`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`), e a API entrou em produção em 2021-03-24. No HEAD, `routes/api.php` agrupa todas as rotas em `Route::prefix('v1')`.

## Consequências

### Positivas

- Mudanças posteriores, como paginação, reagendamento e o `409` para horário já ocupado, entraram sem nova versão. Em 2023-08-01 Beatriz registrou que "o app 3.0 continua usando /api/v1, não precisou de v2" (`contexto/slack/arquitetura.md`).

### Negativas

- O contrato da v1 não pode quebrar enquanto houver app antigo instalado, que é o motivo da própria decisão.

## Divergência entre fontes

O `docs/ARQUITETURA.md` (2019) anuncia GraphQL. O Slack de 2021 e o código mostram REST. Adotei o Slack e o código, porque são posteriores e porque `routes/api.php` confirma o REST. O documento de 2019 está desatualizado nesse ponto.

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24 e 2023-08-01), `docs/ARQUITETURA.md` ("Próximos passos").
- Commits: `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `09c6423`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
