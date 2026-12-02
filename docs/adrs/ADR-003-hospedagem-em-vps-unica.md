---
status: Superseded
date: 2019-04-02
superseded by:
  - "[ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)"
---

# ADR-003 — Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **superseded by:** [ADR-011 — Migração da infraestrutura para a AWS](ADR-011-migracao-da-infraestrutura-para-a-aws.md)

## Contexto

O MVP precisava ir ao ar em julho de 2019 para três clínicas (ata do kickoff, §1). Na lista de pontos de stack da ata aparece: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" e "Envio de e-mail: SMTP do provedor da VPS por enquanto".

## Opções consideradas

- Uma VPS contratada e operada pelo CTO (escolhida).
- Needs Input: as fontes não registram outras opções de hospedagem avaliadas em 2019.

## Decisão

Rodar a produção numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor e backup diário do banco feito pelo provedor (`docs/ARQUITETURA.md`, "Infraestrutura"). O deploy era feito por SSH com `scripts/deploy.sh`, e o `schedule:run` era chamado pelo crontab do servidor (`scripts/crontab`), ambos criados em `48fa4b5`.

Needs Input: o motivo da escolha de uma VPS única. A ata registra a decisão, mas não o porquê; quem decidiu não está mais na empresa.

## Consequências positivas

- Needs Input: as fontes não registram benefícios atribuídos explicitamente à VPS. O MVP foi ao ar na data prevista (Slack #arquitetura 2019-07-01), mas nenhuma fonte liga esse resultado à escolha de hospedagem.

## Consequências negativas

Fatos registrados nas fontes enquanto a VPS esteve em uso:

- 2020-02-11/12: o SMTP da VPS "fica lento de tarde" (Juliana) e o Postgres "já fica apertado na VPS de tarde" (Rafael), fatores citados na decisão da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- 2020-05-06: disco da VPS em 85% por dumps antigos; limpeza manual feita por Rafael (52% em 2020-05-11).
- A operação dependia de uma pessoa: "ele cuida do servidor e dos backups" (ata).

## Evidências

- Commits: `48fa4b5` (2019-06-25, "script de deploy na vps": `scripts/deploy.sh`, `scripts/crontab`), `e4cf1d5` (2020-02-12, `scripts/supervisor/horalis-worker.conf` para o worker "na VPS"), `cad4e26` (2021-06-08, remove os três arquivos e a seção de deploy do `README.md`).
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2; `docs/ARQUITETURA.md` "Infraestrutura"; `contexto/slack/arquitetura.md` 2020-02-11, 2020-02-12, 2020-05-06, 2020-05-11 e 2021-06-07 ("a VPS desliga dia 30").
