---
status: Accepted
date: 2021-02-17
relates to:
  - "[ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)"
amended by:
  - "[ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)"
---

# ADR-010 — Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **relates to:** [ADR-009 — API REST versionada na URL](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)
- **amended by:** [ADR-015 — Schema único com `tenant_id` e escopo global](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

A nova API do app ([ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)) precisava autenticar pacientes, que até então não acessavam o sistema. A clínica precisa conseguir cortar o acesso: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, Slack #arquitetura 2021-02-17).

## Opções consideradas

1. **JWT com `tymon/jwt-auth`** — proposta de Beatriz, que usava no emprego anterior. Juliana apontou que JWT stateless é difícil de revogar; as saídas citadas (blacklist no cache ou token curto com refresh) foram vistas por Rafael como "reinventa[r] sessão em cima de jwt". Rejeitada.
2. **Laravel Sanctum com token opaco guardado no banco** (escolhida): "revogar é apagar a linha" (Rafael); "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Decisão

Autenticar a API com tokens de acesso pessoal do Sanctum, um token por dispositivo (Rafael, 2021-02-17 10:30). Em 2021-02-18 ficou definido que a tabela `personal_access_tokens` ficaria no schema da clínica e que o app mandaria o slug da clínica no login e no header `X-Clinica`, com um middleware ajustando o `search_path` antes do Sanctum (Rafael, 15:20).

Esta parte da regra (local da tabela de tokens e seleção da clínica por header) foi **emendada** pela [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md): `08fab1a` (2022-06-09) moveu a migration de `personal_access_tokens` para o conjunto comum em `database/migrations`, e `9356b12` (2022-07-12) trocou o middleware das rotas protegidas de `['tenant.cabecalho', 'auth:sanctum']` para `['auth:sanctum', 'tenant']`, de modo que a clínica passa a vir do paciente dono do token. O slug continua sendo enviado no login. A escolha de tokens opacos do Sanctum não mudou e segue vigente.

Implementação: `laravel/sanctum` e a migration de `personal_access_tokens` em `database/migrations/tenant` (`4381c6b`); `POST /api/v1/auth/token` com `createToken($dispositivo)` e `Paciente` com `HasApiTokens` (`e75f608`).

## Consequências positivas

- Esperada (Slack 2021-02-17): revogação simples, apagando a linha do token.
- Needs Input: as fontes não registram uso efetivo de revogação nem incidentes ligados à autenticação.

## Consequências negativas

- A identificação da clínica por header acoplou a autenticação ao modelo de schema por clínica ([ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md)) e precisou ser alterada na unificação (emenda da [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md), descrita na Decisão).
- Fato no HEAD: `config/sanctum.php` tem `'expiration' => null`, ou seja, os tokens não expiram por configuração. Needs Input: se isso é intencional; as fontes não falam de política de expiração.

## Evidências

- Commits: `4381c6b` (2021-03-02, "instala sanctum"), `e75f608` (2021-03-04, "login do paciente por token"), `7e10085` (2021-04-20, senha do app na ficha do paciente), `08fab1a` (2022-06-09), `9356b12` (2022-07-12).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` 2021-02-17 10:20–10:30 e 2021-02-18 15:12–15:20; `contexto/atas/2022-05-20-reuniao-tenancy.md` (item "Ajustar API `/api/v1` e jobs para carregar o tenant").
