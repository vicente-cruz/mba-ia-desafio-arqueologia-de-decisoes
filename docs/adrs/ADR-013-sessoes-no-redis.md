---
status: Accepted
date: 2021-08-10
depends on:
  - "[ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)"
relates to:
  - "[ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)"
---

# ADR-013 — Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **depends on:** [ADR-006 — Fila Redis com worker dedicado](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
- **relates to:** [ADR-012 — Anexos no S3 com URL pré-assinada](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`), conforme `docs/ARQUITETURA.md` ("Autenticação"). Quando a segunda instância entrou no balanceador em 2021-08-09, houve "gente sendo deslogada do nada" (Thiago); Juliana explicou: "sessão também tá em arquivo... trocou de instância, perdeu a sessão" (Slack #arquitetura 2021-08-10). O problema apareceu junto com o dos anexos, mas é outro recurso, com outra solução.

## Opções consideradas

- Sessão no Redis já existente (escolhida).
- Needs Input: as fontes não registram outras opções (por exemplo, sessão no banco ou afinidade de sessão no balanceador).

## Decisão

Rafael, 2021-08-10 11:06: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"; 11:13: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe". O Redis existia por causa da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

Implementação: `4e96d46` (2021-08-17) troca o default de `config/session.php` e o `SESSION_DRIVER` do `.env.example` para `redis`.

## Consequências positivas

- Observada (Slack 2021-08-18): "sessão no redis, duas instâncias de volta no balanceador".

## Consequências negativas

- Sessões e fila passam a depender do mesmo Redis (postmortem de 2022: "Redis gerenciado (ElastiCache) para fila e sessões"). Needs Input: as fontes não registram incidente ou avaliação desse acoplamento.

## Evidências

- Commits: `4e96d46` (2021-08-17, "sessões no redis").
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` 2021-08-10 10:46–11:13 e 2021-08-18 08:50; `docs/ARQUITETURA.md` "Autenticação"; `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura").
- **Divergência entre código e rastro:** o mesmo commit `4e96d46` também troca o driver de cache (`config/cache.php`, `CACHE_DRIVER`) de `file` para `redis`. O Slack fala só de sessão ("sessão é só SESSION_DRIVER=redis"). Esta ADR registra apenas a decisão sobre sessões, que é a que tem rastro. Needs Input: quem decidiu mover o cache e por quê.
