# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Date:** 2019-04-02
- **Deciders:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relations:** relates to [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)

## Contexto e problema

Em abril de 2019 a Horalis precisava colocar um MVP de agendamento em produção para três clínicas parceiras em três meses. A ata chama o prazo de "inegociável", porque a mensalidade das parceiras começava a contar em julho (ata do kickoff, seção 1). Faltava escolher a stack e a forma de construir o sistema (ata do kickoff, seção 2).

## Opções consideradas

1. Monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Opção 1. A ata registra três motivos: o time (Rafael e Juliana) domina PHP e Laravel; com três meses de prazo não havia espaço para aprender stack nova nem para manter dois projetos (API + front); e as telas do MVP eram formulários e listagens. A opção 2 foi descartada porque ninguém do time tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado.

No código, o projeto nasce como Laravel 5.8 (`c5c258b`, 2019-04-01). No mesmo dia o front-end de exemplo do skeleton sai com a mensagem "remove frontend do skeleton, vamos de blade puro" (`92b00f0`). Hoje o sistema continua sendo um único monólito Laravel (10, com PHP 8.2, conforme `composer.json`), com views Blade em `resources/views/` e CSS simples em `public/css/painel.css`.

## Consequências

### Positivas

- Um só projeto para desenvolver, testar e publicar, coerente com o prazo do MVP (ata do kickoff).
- Quando a API do app do paciente veio, em 2021, ela pôde morar no mesmo monólito, em `routes/api.php` (ver [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)).

### Negativas

- Segundo a ata, Rafael achava que "pode fazer sentido rever no futuro se houver app ou front mais rico". As fontes não mostram essa revisão: o app de 2021 consome uma API do próprio monólito.
- A aplicação inteira escala como uma unidade: instâncias completas do monólito atrás do balanceador, segundo o postmortem de 2022.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Stack e forma de construir o sistema").
- Rastro: `docs/ARQUITETURA.md` ("É um monólito Laravel (5.8) com as telas renderizadas no servidor em Blade").
- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove o frontend do skeleton).
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`.
