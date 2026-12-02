---
status: Accepted
date: 2019-04-01
---

# ADR-002 — PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01

## Contexto

O projeto inicial da Horalis foi criado em 2019-04-01. A ata do kickoff de 2019-04-02 lista, entre os pontos de stack, apenas: "Banco: Postgres (o Rafael já deixou configurado)". Nenhuma fonte registra discussão sobre a escolha.

## Opções consideradas

- PostgreSQL (escolhida).
- Needs Input: as fontes não registram nenhuma outra opção avaliada. O `config/database.php` do skeleton traz as conexões padrão do Laravel (sqlite, mysql, pgsql, sqlsrv), mas isso é o padrão do framework, não evidência de avaliação.

## Decisão

Usar PostgreSQL como banco de dados relacional da aplicação. No commit inicial `c5c258b`, `config/database.php` passa a ter `'default' => env('DB_CONNECTION', 'pgsql')` e o `docker-compose.yml` de desenvolvimento sobe `postgres:11`.

Needs Input: o motivo da escolha do PostgreSQL. A ata diz apenas que Rafael já havia configurado o banco, e nenhuma fonte registra o motivo da escolha. A nota de `contexto/LEIA-ME.md` diz que quem tomou a maior parte das decisões técnicas entre 2019 e 2024 já não está na empresa e que, para algumas coisas, "ninguém lembra o motivo"; ela não trata especificamente do PostgreSQL.

## Consequências positivas

- O isolamento por schema de 2019 ([ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md)) usou recursos específicos do PostgreSQL (schemas e `search_path`), implementados em `app/Tenancy/GerenciadorSchemas.php` (`7a4da6a`).
- O banco foi mantido em todas as fases, inclusive na migração para o RDS da AWS (postmortem de 2022, "Postgres gerenciado na AWS (RDS)") e nas atualizações de versão no compose (`ea99585` → 13, `3962b4f` → 15, `c83bd4a` → 16).

## Consequências negativas

- Needs Input: as fontes não registram consequências negativas atribuídas à escolha do PostgreSQL em si. Problemas de tempo de migração (postmortem 2022-04-12) decorrem do modelo de um schema por clínica ([ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md)), não do banco.

## Evidências

- Commits: `c5c258b` (2019-04-01, `config/database.php` com default `pgsql`, `docker-compose.yml` com `postgres:11`), `ea99585` (2022-01-18), `3962b4f` (2023-04-11), `c83bd4a` (2024-05-14).
- Arquivos: `config/database.php`, `docker-compose.yml`, `app/Tenancy/GerenciadorSchemas.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2 ("Banco: Postgres (o Rafael já deixou configurado)"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL"); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura").
