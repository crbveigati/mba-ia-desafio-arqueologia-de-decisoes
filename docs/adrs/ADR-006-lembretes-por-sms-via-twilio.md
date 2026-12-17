# ADR-006: Lembretes por SMS através do provedor Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Deciders:** Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relations:** amended by [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md); relates to [ADR-003](ADR-003-lembretes-enviados-de-forma-sincrona-pelo-comando-agendado.md), [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)

## Contexto e problema

Em 2020-03-10 Helena contou que seis clínicas diziam a mesma coisa: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas chegaram a 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp (`contexto/slack/arquitetura.md`).

## Opções consideradas

1. Continuar só no e-mail, melhorando o texto e o horário (por exemplo, um lembrete 24h antes e outro 2h antes), como propôs Marcos. Helena e Rafael rejeitaram: "o paciente não abre o e-mail, não é questão de horário".
2. WhatsApp: segundo Juliana, o WhatsApp oficial era "bem burocrático" naquele momento.
3. SMS por um provedor externo. Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

**Needs Input:** as fontes não registram outros provedores de SMS comparados com o Twilio.

## Decisão

Opção 3: SMS pelo Twilio, num único canal para todas as clínicas, configurado no `.env` ("por enquanto simples", Rafael). O canal de SMS entra em `8aad430`, e o commit `ecca671` troca o padrão de `LEMBRETES_CANAL` de `email` para `sms` em `config/lembretes.php`. A abstração que permitiu trocar o canal está registrada à parte em [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md). O SMS entrou primeiro nas três parceiras e depois nas demais clínicas (Slack, 2020-03-16).

## Consequências

### Positivas

- O lembrete passa a chegar por um meio que o paciente lê mais que o e-mail (motivo declarado por Helena e Rafael).

### Negativas

- Custo por mensagem ("uns centavos", Slack, 2020-03-11). Em 2023, Rafael disse que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, 2023-09-12).
- Dependência de um provedor externo: em 2024-03-11, a instabilidade do Twilio deixou jobs presos e repetidos (`contexto/slack/arquitetura.md`, 2024-03-12).
- Em 2023 o SMS deixou de ser o canal único e passou a ser o fallback do WhatsApp ([ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16), `contexto/slack/geral.md` (2023-09-12).
- Commits: `8aad430`, `ecca671`, `13eb367`.
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
