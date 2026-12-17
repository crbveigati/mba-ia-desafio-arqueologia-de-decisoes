# HLD: Horalis no estado atual (HEAD)

> Retrato da Horalis como ela está no HEAD do repositório (última mudança de código em 2025-11, `989d7cc`), conferido no código. O que só existe em produção e não está no repositório (AWS, Sentry, balanceador) vem dos rastros e está marcado como tal. As escolhas com ADR vigente apontam para a ADR. Decisões substituídas não aparecem aqui como atuais.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, precisa:

- oferecer à equipe da clínica (admin, recepção, profissional) um painel web para agenda, pacientes, profissionais, anexos e lista de espera;
- oferecer ao app do paciente uma API estável e versionada para ver horários, marcar, reagendar, listar e cancelar;
- enviar lembretes de consulta automaticamente, por WhatsApp com fallback para SMS;
- isolar logicamente os dados de centenas de clínicas (900 ativas em 2025-02, segundo `contexto/slack/geral.md`) numa base única, protegendo dados sensíveis de saúde (LGPD).

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)), com três processos a partir da mesma imagem e serviços de apoio:

```
Navegador (equipe) ──HTTPS──> nginx ──FastCGI──> app (PHP-FPM, Laravel)
App do paciente ───HTTPS/JSON /api/v1──┘              │
                                                       ├── PostgreSQL (schema único, tenant_id)
scheduler (schedule:work) ── lembretes:enfileirar ─────┤
                                                       ├── Redis (filas, cache, sessão)
worker (queue:work redis) <── fila notificacoes ───────┤
   └── WhatsApp Cloud API (Meta) / SMS (Twilio)         └── S3 (anexos, URL pré-assinada)
```

| Container (docker-compose.yml) | Papel |
|---|---|
| `nginx` | servidor web, porta 8080, serve `public/` e repassa PHP ao `app` |
| `app` | PHP-FPM com a aplicação: painel Blade e API `/api/v1`; na subida espera o Postgres e roda migrate e seed (`docker/entrypoint.sh`) |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | `php artisan schedule:work` (roda `lembretes:enfileirar` a cada 10 minutos) |
| `postgres` | PostgreSQL 16, bancos `horalis` e `horalis_test` |
| `redis` | Redis 7.2: filas, cache e sessão |
| `s3` | S3 local para desenvolvimento (adobe/s3mock), bucket `horalis-anexos` |

Produção (rastros): AWS, com RDS (Postgres), ElastiCache (Redis), S3 para anexos, duas instâncias da aplicação atrás de balanceador, contêiner de worker e scheduler próprio ([ADR-010](adrs/ADR-010-migracao-da-infraestrutura-da-vps-para-a-aws.md); `docs/postmortems/2022-04-12-deploy-travado.md`). Erros vão para o Sentry. O desenho detalhado de produção não está no repositório (veja Riscos).

Diagramas C4: [`docs/c4/horalis-c1.puml`](c4/horalis-c1.puml), [`horalis-c2.puml`](c4/horalis-c2.puml), [`horalis-c3.puml`](c4/horalis-c3.puml).

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|---|---|---|
| Painel web (controllers + Blade) | `app/Http/Controllers/*.php`, `resources/views/`, `routes/web.php` | login da equipe, agenda, agendamentos, pacientes, profissionais, anexos, lista de espera |
| API v1 do app | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`, `routes/api.php` | token, horários livres, agendamentos (criar, reagendar, listar, cancelar) ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)) |
| Autenticação | sessão (`LoginController`, guard web) e Sanctum (`AuthController`, `config/sanctum.php`) | equipe por sessão no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)); paciente por token opaco por dispositivo ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md)) |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` (`TenantContext`, `TenantScope`, `BelongsToTenant`) | identifica a clínica pelo usuário ou pelo dono do token e aplica escopo global por `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | cálculo de horários livres, usado pelo painel e pela API |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | seleção no fuso de cada clínica, job na fila `notificacoes` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)), canais via `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canal-lembrete-para-canais-de-envio.md)) com `CanalComFallback` WhatsApp → SMS ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), [ADR-006](adrs/ADR-006-lembretes-por-sms-via-twilio.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `AnexoController` | upload no S3 e download por URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | `app/Criptografia/HashCpf.php`, casts em `app/Models/Paciente.php` e `app/Models/Agendamento.php` | CPF e notas clínicas cifrados, `cpf_hash` (HMAC) para busca ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)) |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | log da mudança de status e marcação da lista de espera quando um agendamento é cancelado |
| Comandos | `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` (`app/Console/Commands/`) | rotina de lembretes, relatório de faltas por clínica e conversão de dados para o formato cifrado |

## 4. Fluxo de requisição

**Painel (exemplo: criar agendamento).** Navegador → nginx → PHP-FPM → middleware `auth` (sessão no Redis) → `tenant` (`IdentificarTenant` grava a clínica no `TenantContext`) → `AgendamentoController@store` → models com `BelongsToTenant` (filtro e preenchimento de `tenant_id`) → PostgreSQL → view Blade.

**App do paciente (exemplo: marcar).** `POST /api/v1/auth/token` com e-mail, senha e slug da clínica devolve um token Sanctum. Depois, `POST /api/v1/agendamentos` com `Authorization: Bearer` → `auth:sanctum` → `tenant` (clínica do dono do token) → `Api\V1\AgendamentoController@store`, que confere a disponibilidade dentro de uma transação e responde `409` se o horário acabou de ser ocupado.

**Lembrete.** `scheduler` → `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` → para cada clínica, calcula "agora" no fuso da clínica e seleciona os agendamentos agendados ou confirmados das próximas 24h sem lembrete → trava `Cache::add` por agendamento → `EnviarLembreteAgendamento` na fila `notificacoes` (Redis) → `worker` → `CanalComFallback`: WhatsApp se o paciente tem `aceita_whatsapp`, senão (ou em caso de falha) SMS → grava `lembrete_enviado_em`. O job tem 3 tentativas, timeout de 30 s e backoff de 30/120/300 s.

**Anexo.** Upload → `ArmazenamentoAnexos::guardar` grava em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` no S3. Download → `GET /anexos/{id}` (com login e tenant) → redireciona para uma URL pré-assinada válida por 10 minutos.

## 5. Modelo de dados

Banco PostgreSQL único, schema `public`. As tabelas das clínicas têm `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)):

- `tenants` (nome, slug, timezone)
- `users` (equipe: tenant_id, e-mail, senha, papel)
- `profissionais`, `servicos` (duração), `disponibilidades` (dia da semana, faixa), `bloqueios` (data, data_fim, profissional opcional)
- `pacientes` (nome, `cpf` cifrado, `cpf_hash`, telefone, e-mail, senha do app, `aceita_whatsapp`)
- `agendamentos` (paciente, profissional, serviço, início, fim, status, `notas_clinicas` cifradas, convênio, link de teleconsulta, `lembrete_enviado_em`)
- `anexos` (agendamento, caminho no S3, nome, tipo, tamanho)
- `lista_espera` (data desejada, profissional opcional, `avisado_em`)
- `personal_access_tokens` (Sanctum, com `expires_at`), `failed_jobs`, `password_resets`

Fonte: `database/migrations/`.

## 6. Interfaces públicas

- **Painel web** (`routes/web.php`): `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes` (lista, busca, ficha, cadastro), `/profissionais`, `/lista-espera`.
- **Health check**: `GET /health` → `{"status":"ok"}`.
- **API do app, v1** (`routes/api.php`, [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)): `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET /api/v1/agendamentos`, `POST /api/v1/agendamentos` (com `reagendar_de` para reagendar), `DELETE /api/v1/agendamentos/{id}`.
- **Integrações de saída**: WhatsApp Cloud API (`graph.facebook.com`, template aprovado), Twilio (`api.twilio.com`), S3 e Sentry.
- **Linha de comando**: `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=`, `pacientes:criptografar`.

## 7. Escalabilidade

- A aplicação web não guarda estado local (sessão no Redis, anexos no S3), então escala horizontalmente atrás de um balanceador ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)). Em produção são duas instâncias, segundo o postmortem de 2022.
- Envio de lembretes assíncrono, com worker separado escalável por fila ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Schema único: as migrations rodam uma vez, qualquer que seja o número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- Limites: um único PostgreSQL para todas as clínicas; `lembretes:enfileirar` percorre as clínicas em sequência num único processo; a busca de pacientes é feita no banco (a tentativa com Meilisearch foi revertida em 2023).

## 8. Segurança

- Isolamento lógico por `tenant_id` com escopo global e testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- CPF e notas clínicas cifrados com o cast `encrypted` (chave `APP_KEY`); busca por HMAC com chave separada `CPF_HASH_KEY` ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).
- Equipe autenticada por sessão; pacientes por token opaco revogável do Sanctum ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-tokens-opacos-do-sanctum.md)); a API responde 404 ao tentar cancelar agendamento de outro paciente (`c982411`).
- Anexos nunca públicos: bucket privado e URL pré-assinada de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- WhatsApp só com opt-in do paciente (`aceita_whatsapp`).

## 9. Observabilidade

- Erros: Sentry (pacote sentry/sentry-laravel 4, `config/sentry.php`, `SENTRY_LARAVEL_DSN`), usado na detecção do incidente de 2022.
- Logs: `LOG_CHANNEL=stderr` no `.env.example`. Logs estruturados de mudança de status (`RegistrarMudancaDeStatus`), de aviso à lista de espera e de falha por canal de lembrete (`CanalComFallback`).
- Health check `GET /health` e healthchecks dos contêineres no compose.
- Jobs falhos em `failed_jobs`, com reprocessamento por `queue:retry`.

## 10. Riscos

Riscos e problemas observados na leitura das fontes (não são decisões registradas):

1. **Vazamento entre clínicas por fuga do escopo global.** Uma consulta com `DB::table`, SQL cru ou `withoutGlobalScopes` ignora o `tenant_id`. O `lembretes:enfileirar` e a `lista_espera` filtram `tenant_id` manualmente. A mitigação depende de revisão e de testes.
2. **Rastros desatualizados.** O `docs/ARQUITETURA.md` (2019) ainda descreve schema por clínica, `tenants:migrate`, envio síncrono por SMTP, anexos em disco, sessão em arquivo, VPS, Laravel 5.8, GraphQL e microsserviço de agenda. Nada disso existe hoje. Um agente que o leia como verdade vai errar.
3. **Redis como ponto único** de fila, cache, sessão e trava de lembretes.
4. **Dependência de provedores externos** (Meta e Twilio) para os lembretes. A instabilidade do Twilio em 2024 gerou jobs repetidos. Não há canal alternativo se os dois falharem.
5. **Gestão de chaves.** `APP_KEY` e `CPF_HASH_KEY` protegem dados sensíveis. O `.env.example` traz uma chave fixa de desenvolvimento, e o repositório não descreve como as chaves de produção são guardadas e rotacionadas.
6. **Infraestrutura de produção fora do repositório.** Não há IaC nem pipeline versionados, e o que se sabe de produção vem de rastros de 2021 a 2024.
7. **Fuso horário.** Os horários são gravados no fuso local da clínica, e já houve bug de comparação em UTC (`81c9949`). Qualquer nova rotina com datas carrega esse risco.
8. **Comando `pacientes:criptografar` ainda presente.** É uma rotina de conversão em massa de dados sensíveis, que continua disponível no HEAD.
