---
status: Accepted
date: 2020-02-12
supersedes:
  - "[ADR-005](ADR-005-lembretes-enviados-sincronamente-por-comando-agendado.md)"
---

# ADR-006 — Fila Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **supersedes:** [ADR-005 — Lembretes enviados de forma síncrona por um comando agendado](ADR-005-lembretes-enviados-sincronamente-por-comando-agendado.md)

## Contexto

Em 2020-02-11 a Clínica Movimento reclamou de pacientes recebendo o lembrete duas ou três vezes. Marcos Teixeira identificou que o `lembretes:enviar` levou 14 minutos para rodar e, como o cron o chama a cada 10, duas execuções pegavam os mesmos agendamentos. Juliana apontou que o envio era síncrono, com uma conexão SMTP por e-mail, e que o SMTP da VPS ficava lento à tarde (Slack #arquitetura, 2020-02-11).

## Opções consideradas

1. **Apenas `withoutOverlapping` no schedule** (paliativo sugerido por Rafael) — Juliana: "a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo". Mantido, mas junto com a fila.
2. **Fila com driver `database`** — "o mais fácil, não precisa subir nada novo" (Marcos). Rejeitada por Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, "que já fica apertado na VPS de tarde", e havia "a dúvida de em qual schema essa tabela ficaria".
3. **Amazon SQS** — rejeitada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).
4. **Redis com worker em processo separado** (escolhida).

## Decisão

Tirar o envio de dentro do comando agendado. Rafael, 2020-02-12 10:25–10:26: "redis + worker dedicado. o comando vira `lembretes:enfileirar`, só seleciona o que tem que sair e despacha um job por lembrete. job `EnviarLembreteAgendamento`, na fila `notificacoes`. separa da default pq vai ter outras coisas lá". O `withoutOverlapping` entra junto, e uma trava por agendamento evita despachar o mesmo lembrete duas vezes. No Slack (2020-02-12 10:28–10:29), Juliana pediu a trava e Marcos sugeriu fazê-la com um lock no cache; o commit que introduz o `Cache::add` (`8142e75`) tem Juliana Prado como autora no Git.

Implementação: Redis e worker no `docker-compose.yml` (`e4cf1d5`), job em `app/Jobs/EnviarLembreteAgendamento.php` e `QUEUE_CONNECTION=redis` (`2fb26b9`), `lembretes:enfileirar` com `withoutOverlapping` (`d79772d`), tabela de jobs falhos (`6252025`) e `Cache::add` por agendamento (`8142e75`).

## Consequências positivas

- Observadas no Slack #arquitetura: o enfileiramento passou a rodar em 3 segundos (2020-02-17) e não houve reclamação de duplicado no dia seguinte (2020-02-18).
- Observada no postmortem de 2022-04-12: os jobs de lembrete que falharam durante o incidente "ficaram no Redis e puderam ser reprocessados" com `queue:retry`.
- O Redis passou a ser reaproveitado para sessões em 2021 ([ADR-013](ADR-013-sessoes-no-redis.md)).

## Consequências negativas

- Mais um componente para operar (Redis e processo de worker). Needs Input: as fontes de 2020 não registram custos ou dificuldades operacionais específicas.
- Observado em 2024-03-12 (Slack #arquitetura): a combinação de timeout do job (120 s, 5 tentativas) com o timeout padrão do worker (60 s) fazia o worker matar o job, que voltava para a fila; às vezes o SMS já tinha saído, gerando repetidos. Corrigido por ajuste de parâmetros em `83763e2` (não é nova decisão arquitetural).
- Observado no postmortem de 2022: durante o deploy, jobs de clínicas ainda não migradas falharam, e não havia procedimento para pausar o worker.

## Evidências

- Commits: `e4cf1d5` (2020-02-12), `2fb26b9` (2020-02-13), `d79772d` (2020-02-17), `6252025` (2020-02-19), `8142e75` (2020-02-27), `83763e2` (2024-03-12).
- Arquivos: `docker-compose.yml`, `config/queue.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/slack/arquitetura.md` 2020-02-11 a 2020-02-18 e 2024-03-12; `docs/postmortems/2022-04-12-deploy-travado.md`.
- **Divergência entre fontes:** em 2020-02-12 Marcos propõe rodar "o worker num container separado", e em 2020-02-17 diz "worker rodando no container `worker`, com supervisor reiniciando se cair". O commit `e4cf1d5`, porém, traz `scripts/supervisor/horalis-worker.conf` com o comentário "worker da fila de lembretes na VPS (/etc/supervisor/conf.d/...)", e o serviço `worker` aparece apenas no `docker-compose.yml` de desenvolvimento. A decisão (fila Redis + worker dedicado) não depende disso; a forma exata de execução do worker em produção em 2020 fica como Needs Input. O arquivo versionado foi adotado como evidência do que foi implementado.
