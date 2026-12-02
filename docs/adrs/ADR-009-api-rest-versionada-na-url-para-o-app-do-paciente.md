---
status: Accepted
date: 2021-02-17
relates to:
  - "[ADR-001](ADR-001-monolito-laravel-com-paineis-blade.md)"
  - "[ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)"
---

# ADR-009 — API REST com versão na URL (`/api/v1`) para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **relates to:** [ADR-001 — Monólito Laravel com telas Blade](ADR-001-monolito-laravel-com-paineis-blade.md)
- **relates to:** [ADR-010 — Autenticação da API com tokens opacos do Sanctum](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)

## Contexto

Em 2021-02-17 Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade" e não havia API para o app do paciente (Slack #arquitetura, 2021-02-17); o `routes/api.php` só tinha a rota de exemplo do skeleton, `GET /api/user` (`c5c258b`), que não atendia o app. Um app distribuído por loja não pode forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)** — proposta de Beatriz (escolhida).
2. **Versão no header** — levantada por Marcos ("não seria mais 'correto'?"). Rejeitada: "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz); "vai de URL. simples" (Rafael).

## Decisão

Expor uma API REST para o app dentro do mesmo monólito, em `routes/api.php`, com a versão no caminho. Contrato não pode ser quebrado: "se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar" (Beatriz). Fechamento de Rafael, 10:30: "REST, /api/v1, Sanctum com um token por dispositivo" (a autenticação está na [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)).

Implementação: `Route::prefix('v1')` em `routes/api.php` com controllers em `app/Http/Controllers/Api/V1` (`e75f608`, `c1f87bc`, `5d1b376`, `b267361`), testes dos endpoints (`4f09b9c`). Em produção em 2021-03-24 (Slack).

## Consequências positivas

- Observada: em 2023-07-05, no upgrade para Laravel 10, "a api não mudou nada pra fora" (Rafael), e em 2023-08-01 o app 3.0 "continua usando /api/v1, não precisou de v2" (Beatriz).
- A API ficou no mesmo deploy e no mesmo código do painel ([ADR-001](ADR-001-monolito-laravel-com-paineis-blade.md)), reutilizando models e, desde 2025, o serviço de disponibilidade (`8cd4f7d`).

## Consequências negativas

- Observada no postmortem de 2022-04-12: a API compartilha banco e deploy com o painel, e o app recebeu erro 500 em `GET /api/v1/agendamentos` durante a migração travada.
- Needs Input: as fontes não registram documentação versionada do contrato; o rascunho estava num workspace do Postman (2021-02-22) e o link ficou quebrado em 2022-01-19.

## Evidências

- Commits: `e75f608` (2021-03-04, `routes/api.php` com `prefix('v1')`), `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c` (2021-03-23), `8cd4f7d` (2025-02-18).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AuthController.php`.
- Rastros: `contexto/slack/arquitetura.md` 2021-02-17 10:00–10:30, 2021-02-22, 2021-03-24, 2022-01-19, 2023-07-05 e 2023-08-01; `docs/postmortems/2022-04-12-deploy-travado.md` ("Impacto").
- **Divergência entre fontes:** `docs/ARQUITETURA.md` (2019), em "Próximos passos", previa "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 não menciona GraphQL, e o que foi implementado é REST. Adotada a conversa de 2021 como registro da decisão, por ser contemporânea e corresponder ao código; o documento de 2019 registra uma intenção anterior. Needs Input: se GraphQL foi avaliado e por que foi abandonado.
