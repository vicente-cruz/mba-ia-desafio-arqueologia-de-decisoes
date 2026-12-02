---
status: Accepted
date: 2022-05-04
---

# ADR-014 — Criptografia de CPF e notas clínicas em nível de campo, com hash do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

Depois do incidente de 2022-04-12, a equipe passou a avaliar a unificação dos dados das clínicas num só schema (que viria a ser a [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Rafael e Helena consultaram a DPO externa, Paula Mendes. Em 2022-05-03 ela respondeu por escrito: unificar não é proibido pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

1. **Confiar na criptografia em repouso do banco gerenciado (RDS)**, já ativa. A DPO a considera insuficiente: protege contra quem levar o disco ou um backup, mas "não protege contra acesso pela aplicação nem contra consultas", inclusive "uma consulta mal escrita que traga registros de outra clínica".
2. **Criptografar depois da unificação** — "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'" (DPO).
3. **Criptografar CPF e notas clínicas campo a campo pela aplicação, com um hash com chave do CPF para a busca, antes da unificação** (escolhida).

## Decisão

Rafael, 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". A ata de 2022-05-20 detalha: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel; coluna `cpf_hash` (HMAC-SHA256 com chave própria) para busca; dados existentes convertidos em todos os schemas.

Implementação:

- `1be1d22` — casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`, coluna `cpf` alterada para `text`;
- `98ff77d` — `app/Criptografia/HashCpf.php` (`hash_hmac('sha256', ...)` com `config('app.cpf_hash_key')`, variável `CPF_HASH_KEY`) e busca por `cpf_hash`;
- `1896d92` — comando `pacientes:criptografar` para converter os dados existentes;
- `0b019de` — testes de criptografia e busca por CPF.

A DPO recomendou que a chave do hash ficasse "separada do banco, como a chave de criptografia"; no código, ela vem de variável de ambiente.

## Consequências positivas

- Esperada (DPO): quem olhar a tabela diretamente vê texto embaralhado; só a aplicação, com a chave, lê o conteúdo.
- Esperada (DPO): a busca por CPF continua funcionando pelo hash.
- Comprovado em parte o que a ata de 2022-05-20 pôs como condição para a unificação: os casts e o `cpf_hash` estavam implantados ("Os casts e o `cpf_hash` já estão em produção desde 17/05") e o comando de conversão dos dados existentes, `pacientes:criptografar`, foi disponibilizado (`1896d92`, 2022-05-17). A conversão integral dos dados históricos em todos os schemas não está comprovada (ver Needs Input abaixo).

## Consequências negativas

- O CPF criptografado "não pode ser pesquisado diretamente" (DPO); a busca passa a ser só por igualdade do hash.
- Needs Input: gestão e rotação das chaves (de criptografia e do HMAC) não aparecem nas fontes.
- Needs Input: a DPO pediu para registrar a mudança no RIPD; Rafael diria quando houvesse data. As fontes não confirmam a atualização.
- Needs Input: a ata registra que "falta confirmar que o comando de conversão rodou em todos os schemas sem pendência" e atribui essa confirmação a Juliana Prado (prazo 2022-05-27); não há registro do resultado. A existência do comando (`1896d92`) não prova que ele foi executado em todos os schemas. A mensagem de 2022-06-27 (Slack #arquitetura, "contagens batendo em todas as tabelas") trata da cópia para o schema único e confere contagens de linhas, não a cifragem campo a campo.

## Evidências

- Commits: `1be1d22` (2022-05-10), `98ff77d` (2022-05-12), `1896d92` (2022-05-17), `0b019de` (2022-05-24).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `config/app.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (Paula Mendes, 2022-05-03; Rafael Lima, 2022-05-04 09:15 e 09:21); `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração" e "Responsáveis e próximos passos"); `contexto/slack/arquitetura.md` 2022-06-27 09:10.
- **Divergência de autoria:** o e-mail de Rafael (2022-05-04) diz que Juliana "já começou a olhar a parte de código esta semana"; o primeiro commit (`1be1d22`) é de Rafael, e a ata atribui os casts e o `cpf_hash` a "Rafael e Juliana". Não afeta a decisão; registrado para completude.
