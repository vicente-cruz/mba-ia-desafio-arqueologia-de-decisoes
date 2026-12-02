---
status: Accepted
date: 2019-04-01
relates to:
  - "[ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)"
---

# ADR-001 — Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **relates to:** [ADR-009 — API REST versionada na URL para o app do paciente](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)

## Contexto

Em abril de 2019 a Horalis precisava colocar um MVP de agendamento em produção para três clínicas parceiras em três meses, prazo que a CEO declarou "inegociável" porque a primeira mensalidade começava a contar em julho (ata do kickoff, §1). O time técnico eram duas pessoas: Rafael Lima (CTO) e Juliana Prado (desenvolvedora). As telas do MVP eram agenda, cadastro de pacientes, marcação/remarcação/cancelamento e relatório simples.

## Opções consideradas

1. **Monólito PHP/Laravel com telas server-side em Blade, sem front-end separado** (escolhida).
2. **Back-end em Node com SPA em React** — descartada na ata "porque ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado".

## Decisão

Construir a Horalis como um monólito Laravel, com as telas renderizadas no servidor em Blade e sem build de JavaScript. Motivos registrados na ata do kickoff (§2):

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

O commit `92b00f0` remove do skeleton o `package.json`, o `webpack.mix.js` e os arquivos de `resources/js` e `resources/sass`, com a mensagem "remove frontend do skeleton, vamos de blade puro".

## Consequências positivas

- O MVP entrou em produção para as três parceiras em 2019-07-01 (Slack #arquitetura, Rafael: "MVP no ar pras três parceiras").
- Quando surgiu o app do paciente, a API foi construída dentro do mesmo monólito, em `routes/api.php` (Slack #arquitetura 2021-02-17: "a api mora no mesmo monolito"), sem um segundo projeto de back-end — ver [ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md).
- A stack foi mantida e atualizada ao longo de seis anos (Laravel 5.8 → 10, PHP 7 → 8.2; commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

## Consequências negativas

- A própria ata registra a ressalva de Rafael: "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora". Needs Input: não há registro de que essa revisão tenha sido feita quando o app chegou em 2021; a fonte de 2021 só registra que a API ficaria no monólito.
- Needs Input: as fontes não documentam efeitos negativos observados do modelo monolítico (custo de deploy, acoplamento etc.).

## Evidências

- Commits: `c5c258b` (2019-04-01, "projeto inicial (laravel 5.8)", `composer.json` com `laravel/framework 5.8.*`), `92b00f0` (2019-04-01, remove o front-end do skeleton), `40d1dc9` (2023-07-11, Laravel 10 + PHP 8.2).
- Arquivos: `composer.json`, `webpack.mix.js` (removido em `92b00f0`), `routes/web.php`, `routes/api.php`, `resources/views/`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2 (redação de Juliana Prado, 2019-04-02); `docs/ARQUITETURA.md` "Visão geral" (Rafael Lima, 2019); `contexto/slack/arquitetura.md` 2019-07-01 09:00 e 2021-02-17 10:03.
- **Divergência de data:** os commits `c5c258b` e `92b00f0` (2019-04-01) são de um dia antes da ata do kickoff (2019-04-02), que registra a decisão formalmente. Adotada a data de 2019-04-01, primeiro registro da decisão nas fontes; a ata é usada como fonte dos motivos e da alternativa.
