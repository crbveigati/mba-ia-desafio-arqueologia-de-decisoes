# ADR-015: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Deciders:** Rafael Lima, Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relations:** amends [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md); depends on [ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)

## Contexto e problema

As clínicas pediam WhatsApp desde 2020 (`contexto/slack/arquitetura.md`, 2020-03-10). Rafael explicou em 2023 por que não ficar só no SMS: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, 2023-09-12).

**Needs Input:** a discussão que abriu o piloto. As fontes só mostram o resultado, com um piloto em 40 clínicas em julho e agosto de 2023, sem registro de quando nem por quem foi decidido.

## Opções consideradas

1. Ficar só no SMS ([ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)). Descartada pelo custo e pela leitura menor.
2. WhatsApp por um BSP (intermediário). Juliana: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente".
3. WhatsApp direto na Cloud API da Meta. Rafael: "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete".

## Decisão

Opção 3, anunciada em 2023-09-12: o WhatsApp passa a ser o canal principal em todas as clínicas e o SMS vira fallback. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS. Marcos: entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms" ([ADR-007](ADR-007-interface-canal-lembrete-para-canais-de-envio.md)).

Implementação: `174d1ba` (canal Cloud API), `e1dc55f` (opt-in no cadastro), `16d93d2` (cadeia com fallback) e `0e38e8f` (testes). No HEAD, `config/lembretes.php` define `'canais' => ['whatsapp', 'sms']`, e `app/Lembretes/CanalComFallback.php` tenta cada canal na ordem.

## Consequências

### Positivas

- No piloto de 40 clínicas, as faltas caíram de 18% para 11% (Rafael, `contexto/slack/geral.md`).
- Sem um intermediário a mais guardando dado de paciente.

### Negativas

- Mais um provedor externo (Meta), dependente de template aprovado e de opt-in do paciente.
- O SMS continua necessário como fallback, então as duas integrações seguem em operação.

## Evidências

- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
- Commits: `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
