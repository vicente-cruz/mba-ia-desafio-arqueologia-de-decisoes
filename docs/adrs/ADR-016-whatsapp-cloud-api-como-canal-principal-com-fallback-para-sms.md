---
status: Accepted
date: 2023-09-12
amends:
  - "[ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)"
depends on:
  - "[ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)"
---

# ADR-016 — WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **amends:** [ADR-008 — SMS via Twilio como canal de lembrete](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)
- **depends on:** [ADR-007 — Interface `CanalLembrete`](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)

## Contexto

Em 2020 as clínicas já pediam WhatsApp, mas o time escolheu SMS porque o WhatsApp oficial era "bem burocrático" ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Em 2023 foi feito um piloto com 40 clínicas em julho e agosto. No anúncio de 2023-09-12 (Slack #geral), Rafael informou: "faltas caíram de 18% pra 11%".

Needs Input: como o piloto foi operado. Não há commits de WhatsApp antes de `174d1ba` (2023-09-05), e nenhum rastro descreve a configuração do piloto.

## Opções consideradas

1. **Ficar só no SMS** — pergunta de Thiago ("por que não ficamos só no SMS, já que funcionava?"). Rejeitada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por meio de um BSP** (Business Solution Provider) — Juliana: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente". Rejeitada.
3. **WhatsApp direto na Cloud API da Meta, com SMS como fallback** (escolhida): "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Decisão

Rafael, 2023-09-12: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback. o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes".

Implementação, como mais uma implementação de `CanalLembrete` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)):

- `174d1ba` — `app/Lembretes/Canais/WhatsAppCloud.php` (Graph API da Meta, mensagem de template);
- `e1dc55f` — coluna `aceita_whatsapp` e opt-in no cadastro do paciente no painel;
- `16d93d2` — `CanalComFallback` e `FabricaDeCanais`; `config/lembretes.php` com `'canais' => ['whatsapp', 'sms']`; a escolha única por `LEMBRETES_CANAL` deixa de existir;
- `0e38e8f` — testes do fallback.

Esta decisão **emenda** a [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md): o SMS via Twilio continua em uso, mas deixa de ser o canal único e passa a ser o fallback.

## Consequências positivas

- Relatada no anúncio (piloto, 40 clínicas): faltas de 18% para 11%. Rafael pediu que a divulgação dissesse "nas clínicas do piloto".
- Observada pelo time: "quase não mexemos no job" (Marcos); "a interface de 2020 se pagou" (Juliana).

## Consequências negativas

- Mais um provedor externo (Meta) e dependência de template aprovado no gerenciador da Meta.
- O aceite ficou só no painel no lançamento; "no app entra na próxima versão" (Beatriz). Needs Input: se entrou.
- A partir de `16d93d2`, o `EmailCanal` deixou de fazer parte da composição de canais; a classe foi apagada depois (`5b4aca3`, 2023-12-05) e o mailhog saiu do compose (`9ca4b39`, 2024-06-11). Needs Input: as fontes não registram uma discussão sobre abandonar o e-mail como canal.

## Evidências

- Commits: `174d1ba` (2023-09-05), `e1dc55f` (2023-09-06), `16d93d2` (2023-09-12), `0e38e8f` (2023-09-19), `5b4aca3` (2023-12-05).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` 2023-09-12 10:00–10:32; `contexto/slack/arquitetura.md` 2020-03-10 10:06–10:10.
