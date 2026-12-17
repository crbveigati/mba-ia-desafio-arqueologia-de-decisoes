# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Date:** 2021-08-10
- **Deciders:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relations:** supersedes [ADR-004](ADR-004-anexos-no-disco-local-do-servidor.md); relates to [ADR-010](ADR-010-migracao-da-infraestrutura-da-vps-para-a-aws.md), [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Em 2021-08-09 Thiago subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": um exame enviado de manhã dava 404, e Marcos reproduziu o erro de forma intermitente. Juliana explicou que os anexos iam para "storage/app/anexos" (diretório citado no docs/ARQUITETURA.md, que não é versionado), no disco local, e que o upload tinha caído numa instância e o download na outra. A segunda instância foi retirada até o problema ser resolvido (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

1. Manter os anexos no disco local ([ADR-004](ADR-004-anexos-no-disco-local-do-servidor.md)), com uma única instância da aplicação.
2. Guardar os anexos no S3, com download por URL pré-assinada.

**Needs Input:** as fontes não registram outras alternativas, como um disco compartilhado entre instâncias.

## Decisão

Opção 2. Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação só com put/get. Juliana fez o upload e o download, e Thiago fez o disco S3 e o comando para copiar os arquivos existentes. Os cerca de 41 mil arquivos foram copiados, as duas instâncias voltaram ao balanceador em 2021-08-18 e os arquivos locais foram apagados em 2021-08-19 (Slack).

Implementação: `72295a3` (disco s3 e S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando `anexos:migrar-para-s3`, removido depois de executado em `d7a7363`). No HEAD, `app/Anexos/ArmazenamentoAnexos.php` grava em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}` no disco `s3` e gera URLs válidas por 10 minutos.

## Consequências

### Positivas

- Upload e download passaram a funcionar alternando instâncias (Marcos testou em 2021-08-18).
- O arquivo nunca fica público, e o acesso expira em poucos minutos.

### Negativas

- Dependência do S3 e, em desenvolvimento, de um serviço que imita o S3. Esse serviço local mudou ao longo do tempo: era MinIO em `72295a3` e hoje é a imagem adobe/s3mock no `docker-compose.yml` (`23ac85a`).
- Quem recebe a URL pode baixar o arquivo enquanto ela estiver válida, sem passar de novo pela aplicação (decorrência do mecanismo de URL pré-assinada; o prazo curto é a mitigação escolhida).

## Evidências

- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `d7a7363`.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`.
