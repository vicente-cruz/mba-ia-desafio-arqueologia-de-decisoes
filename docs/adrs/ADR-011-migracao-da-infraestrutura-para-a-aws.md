---
status: Accepted
date: 2021-06-07
supersedes:
  - "[ADR-003](ADR-003-hospedagem-em-vps-unica.md)"
relates to:
  - "[ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)"
---

# ADR-011 — Migração da infraestrutura de produção para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **supersedes:** [ADR-003 — Hospedagem em uma VPS única](ADR-003-hospedagem-em-vps-unica.md)
- **relates to:** [ADR-012 — Anexos no S3 com URL pré-assinada](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

Desde 2019 a produção rodava numa única VPS ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)). Em 2020-02-12, ao escolher a fila, Rafael havia descartado o SQS dizendo "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê". O registro seguinte sobre o assunto já é o da migração concluída: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (Rafael, Slack #arquitetura 2021-06-07).

Needs Input: o motivo da migração. Nenhum rastro registra a discussão; `contexto/LEIA-ME.md` avisa que "há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas".

## Opções consideradas

- Migrar para a AWS (escolhida).
- Needs Input: as fontes não registram quais alternativas foram avaliadas (permanecer na VPS, outro provedor etc.).

## Decisão

Mover a produção para a AWS, com PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker (Slack #arquitetura 2021-06-07). O postmortem de 2022-04-12 descreve o ambiente resultante: RDS com uma instância, duas instâncias da aplicação Laravel atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões, Sentry, e deploy feito por pipeline.

Mudanças no repositório ligadas à saída da VPS:

- `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer"): `TrustProxies` passa a confiar em todos os proxies e o log vai para `stderr`;
- `cad4e26` (2021-06-08, "remove script de deploy da vps"): apaga `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`;
- `d93c79b` (2021-06-15, "scheduler em contêiner próprio"): serviço `scheduler` com `php artisan schedule:work` no `docker-compose.yml`. Needs Input: o commit e o rastro não dizem se isso espelha a produção; a ligação com a migração é inferida pela proximidade das datas e pela remoção do crontab da VPS uma semana antes.

## Consequências positivas

- Needs Input: nenhum benefício é atribuído explicitamente à migração nas fontes. Fatos posteriores possíveis por causa dela (segunda instância em 2021-08-09, `ElastiCache` reutilizado para sessões) estão registrados nas ADRs [012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [013](ADR-013-sessoes-no-redis.md).

## Consequências negativas

- Observada em 2021-08-10: ao subir a segunda instância atrás do balanceador, anexos em disco local e sessões em arquivo quebraram (404 em anexos, usuários deslogados), e a segunda instância foi retirada até a correção ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](ADR-013-sessoes-no-redis.md)).
- O limite de conexões do RDS "já é uma preocupação hoje" (ata de 2022-05-20, opção b).
- Needs Input: após a migração, a fila permaneceu em Redis (ElastiCache). As fontes não registram se o SQS foi reavaliado, como Rafael havia condicionado em 2020.

## Evidências

- Commits: `69b2887` (2021-05-11), `cad4e26` (2021-06-08), `d93c79b` (2021-06-15), `3f8c39d` (2021-06-22, rota `/health`).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`, `scripts/crontab`, `docker-compose.yml`, `routes/web.php`.
- Rastros: `contexto/slack/arquitetura.md` 2020-02-12 10:18–10:19 e 2021-06-07 09:35; `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura"); `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b); `contexto/LEIA-ME.md`.
- **Divergência de data:** o Slack de 2021-06-07 diz que a migração "terminou na sexta" (2021-06-04), mas o primeiro commit ligado a ela é de 2021-05-11 e a remoção dos scripts da VPS é de 2021-06-08. Adotada a data do único rastro que registra a decisão como fato consumado (2021-06-07).
