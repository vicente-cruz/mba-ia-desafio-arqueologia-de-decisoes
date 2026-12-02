---
status: Accepted
date: 2020-03-10
depends on:
  - "[ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)"
amended by:
  - "[ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)"
---

# ADR-008 — SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **depends on:** [ADR-007 — Interface `CanalLembrete` para os canais de lembrete](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)
- **amended by:** [ADR-016 — WhatsApp como canal principal com fallback para SMS](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Desde o MVP os lembretes saíam por e-mail. Em 2020-03-10 Helena Duarte relatou que seis clínicas diziam o mesmo: "paciente não lê e-mail"; a Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp (Slack #arquitetura, 2020-03-10).

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24h e 2h antes) — proposta de Marcos. Rejeitada: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).
2. **WhatsApp** — "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (Juliana). Adiado; retomado em 2023 ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
3. **SMS por provedor externo (Twilio)** (escolhida).

## Decisão

Enviar os lembretes por SMS usando um provedor externo, o Twilio. Rafael: "vamos de SMS"; "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro". O SMS é uma implementação de `CanalLembrete` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)), e um único canal vale para todas as clínicas, escolhido no `.env`.

Implementação: `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php` (`8aad430`); `LEMBRETES_CANAL=sms` no `.env.example` e como default (`ecca671`); testes dos canais (`4c4d6a8`). Em produção primeiro nas três parceiras, em 2020-03-16 (Slack).

Needs Input: se outros provedores de SMS foram comparados. A única justificativa registrada para o Twilio é "API simples e tem número brasileiro".

## Consequências positivas

- Needs Input: as fontes não registram a taxa de faltas depois da adoção do SMS em 2020. O único número posterior é de 2023: no piloto do WhatsApp, "o SMS é o 18%" (Rafael, Slack #geral 2023-09-12), contra 22% relatado com e-mail em fevereiro de 2020; os dois números vêm de recortes diferentes de clínicas e não são diretamente comparáveis.

## Consequências negativas

- Custo por mensagem: "uns centavos" (Marcos, 2020-03-11); em 2023 Rafael diz que o SMS "é caro por mensagem". Needs Input: valores (a planilha citada não está nas fontes).
- Dependência de provedor externo: em 2024-03-11 o Twilio "ficou instável (... estourando timeout direto)", com jobs presos e SMS repetidos (Slack #arquitetura 2024-03-12).
- Correção posterior de formatação de telefone sem DDD (`13eb367`, 2020-09-09).

## Evidências

- Commits: `8aad430` (2020-03-12, "canal de sms (twilio)"), `ecca671` (2020-03-16), `4c4d6a8` (2020-05-06), `13eb367` (2020-09-09), `16d93d2` (2023-09-12).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `.env.example`, `app/Providers/AppServiceProvider.php`.
- Rastros: `contexto/slack/arquitetura.md` 2020-03-10 10:02–10:31, 2020-03-11, 2020-03-16 e 2024-03-12; `contexto/slack/geral.md` 2023-09-12 10:15–10:18.
