---
status: Superseded
date: 2019-04-02
superseded by:
  - "[ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)"
depends on:
  - "[ADR-002](ADR-002-postgresql-como-banco-de-dados.md)"
---

# ADR-004 — Isolamento das clínicas por schema PostgreSQL

- **Status:** Superseded
- **Data:** 2019-04-02
- **superseded by:** [ADR-015 — Schema único com `tenant_id` e escopo global](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)
- **depends on:** [ADR-002 — PostgreSQL como banco de dados](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto

A Horalis guarda dados de saúde de pacientes, que a LGPD trata como sensíveis. No kickoff de 2019-04-02, a CEO trouxe a orientação do advogado da empresa: os dados de cada clínica devem ficar isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata, §3).

## Opções consideradas

1. **Um schema por clínica (`clinica_<slug>`) no mesmo banco** (escolhida).
2. **Banco único com coluna `clinica_id` em cada tabela** — descartada na ata "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Decisão

Cada clínica ganha seu próprio schema PostgreSQL com as mesmas tabelas. O schema `public` guarda só `tenants` e `users`; a aplicação identifica a clínica pelo usuário logado e troca o `search_path` em cada requisição (`docs/ARQUITETURA.md`, "Banco de dados e clínicas"). Implementação:

- `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Tenancy/GerenciadorSchemas.php` (`7a4da6a`) — `search_path` para `clinica_<slug>, public`;
- migrations da clínica em `database/migrations/tenant`, aplicadas em todos os schemas por `php artisan tenants:migrate` (`797ec44`);
- `php artisan tenants:criar` cria registro, schema e usuário admin (`47031f4`).

## Consequências positivas

- Esperada (ata e `docs/ARQUITETURA.md`): uma consulta esquecida sem filtro não enxerga outra clínica.
- Needs Input: as fontes não registram incidente de vazamento evitado nem outra medição do benefício.

## Consequências negativas

- Prevista na própria ata: "vai ser preciso um jeito de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entrar".
- Regra operacional frágil registrada em `docs/ARQUITETURA.md`: migration de tabela da clínica fora de `database/migrations/tenant` cria a tabela só no `public` "e a tela quebra".
- O comando de migração precisou de ajustes sucessivos: progresso (`6d40f5d`, 2019-11-05), seguir quando um schema falha (`827eee1`, 2020-12-02), log do tempo por schema (`d2bbdab`, 2022-04-20).
- Observada no postmortem de 2022-04-12: com 380 schemas, `tenants:migrate` levou cerca de 5h30; o código novo ficou no ar antes da migração e todas as clínicas tiveram erro 500 em algum momento. Em 2020, com cerca de 60 clínicas, uma migração parecida levava uns 10 minutos.

## Evidências

- Commits: `3b304c1` (2019-05-06, "wip tenancy"), `7a4da6a` (2019-05-08), `797ec44` (2019-05-10), `47031f4` (2019-05-17), `6d40f5d`, `827eee1`, `d2bbdab`; removido em `827b1b7` (2022-06-28).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §3; `docs/ARQUITETURA.md` "Banco de dados e clínicas"; `contexto/slack/arquitetura.md` 2019-05-14; `docs/postmortems/2022-04-12-deploy-travado.md`.
