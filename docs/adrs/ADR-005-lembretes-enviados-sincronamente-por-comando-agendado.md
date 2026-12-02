---
status: Superseded
date: 2019-06-03
superseded by:
  - "[ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)"
---

# ADR-005 — Lembretes enviados de forma síncrona por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **superseded by:** [ADR-006 — Fila Redis com worker dedicado para lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail" (ata do kickoff, §1). Entre os pontos de stack, a ata registra "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto". Em junho de 2019 eram três clínicas.

## Opções consideradas

- Comando agendado que envia os e-mails de forma síncrona, dentro da própria execução (escolhida).
- Needs Input: as fontes não registram outras opções avaliadas em 2019 (por exemplo, fila). A palavra "por enquanto" indica que a solução era vista como provisória, mas não diz o que se pretendia depois.

## Decisão

O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos e disparado pelo cron do servidor, percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em` (`2187466`; `docs/ARQUITETURA.md`, "Lembretes").

Motivo registrado: Rafael, Slack #arquitetura 2019-06-03 15:42 — "por enquanto síncrono mesmo, são 3 clínicas".

## Consequências positivas

- Solução simples, sem componente extra além do cron, adequada ao volume da época segundo o próprio decisor. Juliana, em 2020: "quando eu escrevi isso eram 3 clínicas e rodava em 20 segundos".

## Consequências negativas

- Observada em 2020-02-11 (Slack #arquitetura): com mais clínicas, a execução das 18h levou 14 minutos; como o cron chama a cada 10, a execução seguinte começava antes do fim da anterior e as duas pegavam os mesmos agendamentos, gerando lembretes duplicados e triplicados. O envio síncrono, com uma conexão SMTP por e-mail e SMTP lento à tarde, aumentava a duração.

## Evidências

- Commits: `2187466` (2019-06-04, "lembrete de consulta por email"), `4115d91` (2019-07-05, não envia para agendamento cancelado), `136dc02` (2019-09-18, testes do comando); substituído em `d79772d` (2020-02-17).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Console/Kernel.php`, `app/Mail/LembreteConsulta.php`, `scripts/crontab`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §1 e §2; `contexto/slack/arquitetura.md` 2019-06-03 15:40–15:42 e 2020-02-11; `docs/ARQUITETURA.md` "Lembretes".
- **Divergência de data:** no Slack, em 2019-06-03, Juliana diz que o lembrete está "pronto"; o commit `2187466` é de 2019-06-04 e de autoria de Rafael. Adotada a data do rastro (2019-06-03), que registra a decisão do envio síncrono; o commit é a implementação.
