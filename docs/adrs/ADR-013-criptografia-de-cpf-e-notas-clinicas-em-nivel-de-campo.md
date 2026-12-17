# ADR-013: Criptografia de CPF e notas clínicas em nível de campo, com hash para busca

- **Status:** Accepted
- **Date:** 2022-05-04
- **Deciders:** Rafael Lima e Helena Duarte, com a orientação de Paula Mendes (DPO)
- **Relations:** relates to [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe passou a avaliar unificar os dados das clínicas numa base só. Consultada, a DPO respondeu por e-mail em 2022-05-03: se os dados forem unificados, o nível de proteção que hoje vem "de graça" pela separação deixa de existir. A criptografia em repouso do banco gerenciado protege contra o roubo de disco ou de backup, mas não contra o acesso pela aplicação, nem contra "uma consulta mal escrita que traga registros de outra clínica" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

1. Confiar só na criptografia em repouso do banco gerenciado, que a DPO considerou insuficiente.
2. Criptografar na aplicação, campo a campo, as notas clínicas e o CPF, com um hash com chave do CPF para manter a busca. A chave fica separada do banco.
3. Unificar primeiro e "criptografar depois", que a DPO desaconselhou.

## Decisão

Opção 2, antes de qualquer unificação. Rafael respondeu em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". A ata de 2022-05-20 detalha: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel, coluna `cpf_hash` (HMAC-SHA256 com chave própria) e conversão dos dados existentes.

Implementação: `1be1d22` (casts), `98ff77d` (`cpf_hash` e busca), `1896d92` (comando `pacientes:criptografar`) e `0b019de` (testes). No HEAD: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `CPF_HASH_KEY` no `.env.example`.

## Consequências

### Positivas

- Quem olha a tabela diretamente vê texto cifrado, e só a aplicação, com a chave, consegue ler (e-mail da DPO).
- A recepção continua buscando paciente por CPF pelo hash.
- Era a condição para a unificação seguir ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas

- Os campos cifrados não podem ser pesquisados nem ordenados no banco. A busca por CPF depende do hash e da chave `CPF_HASH_KEY`, que precisa ficar fora do banco.
- **Needs Input:** as fontes não registram como a chave é guardada e rotacionada em produção.

## Evidências

- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (mensagens de 2022-05-03 e 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `tests/Feature/CriptografiaTest.php`.
