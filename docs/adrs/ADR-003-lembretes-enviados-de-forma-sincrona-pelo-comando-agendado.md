# ADR-003: Lembretes enviados de forma síncrona pelo comando agendado

- **Status:** Superseded
- **Date:** 2019-06-04
- **Deciders:** Juliana Prado, Rafael Lima
- **Relations:** superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md); relates to [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)

## Contexto e problema

O escopo do MVP incluía o "lembrete do atendimento para o paciente por e-mail", e a ata do kickoff registrou "Lembretes: comando agendado no cron (detalhes com a Juliana)". Faltava definir como o envio seria feito.

## Opções consideradas

1. Um comando agendado (`lembretes:enviar`) que seleciona os agendamentos das próximas 24 horas e envia cada e-mail na hora, de forma síncrona, pelo SMTP configurado no `.env`.
2. **Needs Input:** as fontes não registram outras opções avaliadas em 2019, como usar fila desde o início. Falta saber se alguma alternativa chegou a ser discutida.

## Decisão

Opção 1. O commit `2187466` (2019-06-04) cria `app/Console/Commands/EnviarLembretes.php` e agenda o comando a cada 10 minutos em `app/Console/Kernel.php`. O único porquê registrado é uma mensagem de Rafael em 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`). O `docs/ARQUITETURA.md` descreve o funcionamento: o envio acontece "de forma síncrona, pelo SMTP configurado no `.env`".

## Consequências

### Positivas

- Implementação simples, sem infraestrutura extra e adequada ao volume de três clínicas (Slack, 2019-06-03).

### Negativas

- Em 2020-02-11, já com mais clínicas, uma execução levou 14 minutos. Como o cron chama o comando a cada 10, duas execuções se sobrepunham e pacientes recebiam o lembrete duas ou três vezes (`contexto/slack/arquitetura.md`). Isso levou a [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md).

## Evidências

- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `docs/ARQUITETURA.md` (seção "Lembretes").
- Commits: `2187466`, `4115d91`, `136dc02`; substituído em `d79772d`.
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `app/Console/Kernel.php`.
