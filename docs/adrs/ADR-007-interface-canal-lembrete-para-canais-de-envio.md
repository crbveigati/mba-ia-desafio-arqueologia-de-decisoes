# ADR-007: Interface CanalLembrete para desacoplar o envio do canal

- **Status:** Accepted
- **Date:** 2020-03-10
- **Deciders:** Rafael Lima, Marcos Teixeira, Helena Duarte
- **Relations:** relates to [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md), [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Quando o SMS foi escolhido ([ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)), Helena pediu: "um dia vai ter WhatsApp, deixa preparado". Até ali o job de lembrete chamava o envio de e-mail diretamente (`contexto/slack/arquitetura.md`, 2020-03-10).

## Opções consideradas

1. O job chamar o Twilio diretamente.
2. Uma interface de canal, com o e-mail e o SMS como implementações.

## Decisão

Opção 2. Nas palavras de Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma". A interface foi implementada no mesmo dia em `850b301` (`app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`), e o SMS veio por cima dela em `8aad430`. Um canal de log para desenvolvimento entrou depois, em `8e6ba6a`.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`", com uma cadeia de fallback, e "quase não mexemos no job". Juliana resumiu: "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12). Ver [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md).
- Em desenvolvimento, os canais rodam com o driver `log` (`app/Lembretes/Canais/LogCanal.php`).

### Negativas

- **Needs Input:** as fontes não registram custos ou problemas atribuídos à abstração.

## Evidências

- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
- Commits: `850b301`, `8aad430`, `4c4d6a8`, `8e6ba6a`.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
