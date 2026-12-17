# ADR-004: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Date:** 2019-06-07
- **Deciders:** Needs Input (o commit é de Juliana Prado; as fontes não dizem quem decidiu)
- **Relations:** superseded by [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A recepção precisava anexar exames e documentos aos agendamentos. O commit `33e9bfb` (2019-06-07, "upload de anexos no agendamento") cria a tabela `anexos`, o `AnexoController` e um disco `anexos` em `config/filesystems.php`.

## Opções consideradas

- **Needs Input:** nenhuma fonte registra as alternativas avaliadas, como armazenamento de objetos, nem a discussão que levou ao disco local. Falta saber se foi uma escolha deliberada ou o padrão do framework.

## Decisão

Os arquivos são gravados no disco local do servidor, em "storage/app/anexos" (diretório citado no docs/ARQUITETURA.md, que não é versionado), separados por agendamento. O download passa pelo Laravel (`GET /anexos/{id}`), que confere o login (`docs/ARQUITETURA.md`, seção "Anexos"; `33e9bfb`).

**Needs Input:** o porquê. O documento de arquitetura descreve o mecanismo, mas não o motivo. "A produção era uma única VPS" soa como hipótese razoável, mas nenhuma fonte a dá como motivo, então ela não é registrada como tal.

## Consequências

### Positivas

- O arquivo só é entregue depois que a aplicação confere o login (`docs/ARQUITETURA.md`).

### Negativas

- Os arquivos ficam presos a uma máquina. Em 2021-08-10, quando a segunda instância da aplicação subiu atrás do balanceador, um upload feito numa instância dava 404 na outra ("o anexo sumiu") (`contexto/slack/arquitetura.md`). Isso levou a [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md).

## Evidências

- Rastros: `docs/ARQUITETURA.md` (seção "Anexos"), `contexto/slack/arquitetura.md` (2021-08-10).
- Commits: `33e9bfb`; substituído em `1eec607` e `220dd2e`.
- Arquivos: `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`.
