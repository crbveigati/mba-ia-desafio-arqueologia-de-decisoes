# ADR-005: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Date:** 2020-02-12
- **Deciders:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relations:** supersedes [ADR-003](ADR-003-lembretes-enviados-de-forma-sincrona-pelo-comando-agendado.md)

## Contexto e problema

Em 2020-02-11 a Clínica Movimento reclamou de lembretes duplicados. Marcos viu que o `lembretes:enviar` tinha levado 14 minutos. Como o cron chama o comando a cada 10, a execução seguinte começava antes da anterior acabar e as duas pegavam os mesmos agendamentos. Juliana atribuiu a lentidão ao envio síncrono, com uma conexão SMTP por e-mail num SMTP da VPS que ficava lento à tarde. Rafael sugeriu `withoutOverlapping` como paliativo. Juliana observou que isso resolvia a duplicação, mas não o tempo (`contexto/slack/arquitetura.md`).

## Opções consideradas

1. Só `withoutOverlapping` no schedule: resolve a duplicação, mas os lembretes atrasam.
2. Fila com o driver `database`: era a mais fácil, bastava a tabela `jobs`. Rafael rejeitou: o worker faria polling e lock na tabela o tempo todo, pesando no Postgres, "que já fica apertado na VPS de tarde". Havia também a dúvida de em qual schema a tabela ficaria.
3. Fila no SQS: descartada porque a empresa não estava na AWS ("não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê").
4. Fila no Redis, com o worker num contêiner separado.

## Decisão

Opção 4, com o `withoutOverlapping` junto. O comando virou `lembretes:enfileirar`, que só seleciona o que tem que sair e despacha um job `EnviarLembreteAgendamento` por lembrete. Os jobs vão para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". Uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes (`contexto/slack/arquitetura.md`, 2020-02-12).

Implementação: Redis e worker no compose (`e4cf1d5`), job (`2fb26b9`), troca do comando (`d79772d`), tabela de failed jobs (`6252025`) e trava contra duplicados (`8142e75`). No HEAD, `app/Console/Kernel.php` agenda `lembretes:enfileirar` com `everyTenMinutes()->withoutOverlapping()`, `app/Console/Commands/EnfileirarLembretes.php` usa `Cache::add` por agendamento e o `docker-compose.yml` tem o serviço `worker`, que roda `queue:work redis --queue=notificacoes,default`.

## Consequências

### Positivas

- O enfileiramento passou a rodar em cerca de 3 segundos, e não houve reclamação de duplicado no dia seguinte ao deploy (Slack, 2020-02-17 e 2020-02-18).
- Lembretes que falham podem ser reprocessados. No incidente de 2022, os jobs "ficaram no Redis e puderam ser reprocessados" (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Mais um serviço (Redis) e mais um processo (worker) para operar. Em 2024, depois de jobs repetidos durante uma instabilidade do provedor de SMS, os parâmetros de timeout, tentativas e backoff precisaram de ajuste (`83763e2`; Slack, 2024-03-12). O ajuste em si não é uma decisão nova (ver o índice).

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18), `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`.
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
