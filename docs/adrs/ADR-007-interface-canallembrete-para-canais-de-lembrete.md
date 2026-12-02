---
status: Accepted
date: 2020-03-10
---

# ADR-007 — Interface `CanalLembrete` para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10

## Contexto

Em 2020-03-10 o time decidiu passar a enviar lembretes por SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Na mesma conversa, Helena Duarte pediu: "e um dia vai ter WhatsApp, deixa preparado" (Slack #arquitetura, 10:22). Até então o job `EnviarLembreteAgendamento` chamava o `Mail` do Laravel diretamente.

## Opções consideradas

1. **O job chamar o provedor de SMS diretamente** — rejeitada por Rafael na mesma mensagem em que propôs a interface: "então o job não chama o Twilio direto".
2. **Interface `CanalLembrete` com `enviar($paciente, $mensagem)`, com o e-mail como uma implementação e o SMS como outra** (escolhida).

Sobre quem escolhe o canal (política de seleção registrada na mesma conversa; ver o alcance da vigência na Decisão):

1. **A clínica, nas configurações** (pergunta de Juliana) — não adotada naquele momento.
2. **Um canal para todos, configurado no `.env`** (escolhida): "por enquanto simples" (Rafael).

## Decisão

Criar a interface `App\Lembretes\CanalLembrete` e fazer o job depender dela, não de um provedor. Rafael, 2020-03-10 10:24: "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma". O canal concreto é resolvido no container de serviços a partir da configuração.

Alcance da vigência:

- **Vigente:** a interface `CanalLembrete` como contrato entre o job e os provedores. No HEAD, `SmsTwilio`, `WhatsAppCloud`, `LogCanal` e o próprio `CanalComFallback` a implementam.
- **Histórica (2020–2023):** a política de um único canal global, escolhido por `LEMBRETES_CANAL` no `.env` (`config/lembretes.php`; default `sms` desde `ecca671`, ligado à [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Ela deixou de existir em `16d93d2` (2023-09-12), quando a [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) passou a compor WhatsApp e SMS em cadeia (`'canais' => ['whatsapp', 'sms']`). Essa mudança é coberta pela ADR-016, que depende desta interface; não altera o contrato aqui decidido.

Implementação: `850b301` cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, remove `app/Mail/LembreteConsulta.php` e liga a interface no `AppServiceProvider`.

## Consequências positivas

- Observada em 2023-09-12 (Slack #geral), na chegada do WhatsApp: "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos); "a interface de 2020 se pagou" (Juliana). Ver [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md).
- Permitiu um canal de log para desenvolvimento (`8e6ba6a`, "canal log pros lembretes em dev"; hoje `app/Lembretes/Canais/LogCanal.php`).

## Consequências negativas

- Enquanto vigorou a política de "um canal pra todo mundo, configurado no .env" (até `16d93d2`, 2023), não havia escolha de canal por clínica ou por paciente. Needs Input: as fontes não registram se isso gerou problema.
- Needs Input: as fontes não registram outros custos atribuídos à abstração.

## Evidências

- Commits: `850b301` (2020-03-10, "interface de canal pros lembretes"), `8aad430` (2020-03-12), `ecca671` (2020-03-16), `8e6ba6a` (2020-07-08), `16d93d2` (2023-09-12).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/CanalComFallback.php`.
- Rastros: `contexto/slack/arquitetura.md` 2020-03-10 10:22–10:31; `contexto/slack/geral.md` 2023-09-12 10:05–10:06.
