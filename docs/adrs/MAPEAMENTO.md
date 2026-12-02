# Mapeamento de decisões — matriz de evidências (artefato intermediário)

> Artefato de investigação. **Não é ADR.** Serve para rastrear de onde saiu cada afirmação das ADRs e por que cada candidato foi aceito ou descartado.
>
> - Base oficial: `683762ff17c93179b597bb06c703a80d82d82d06` (upstream `devfullcycle/mba-ia-desafio-arqueologia-de-decisoes`, `main`), 163 commits, histórico linear sem merges.
> - Fontes: código e histórico do git (`git log`, `git show`, `git log -S`), rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/2022-04-12-deploy-travado.md`.
> - Convenções: **F** = fato observado (commit/arquivo); **R** = afirmado em rastro (com data/autor); **NI** = Needs Input (a fonte não responde).

## Checkpoint

| Fase | Situação |
|------|----------|
| 0 — Preparação | concluída (base verificada contra o upstream, branch `feat/arqueologia-de-decisoes`, Java 21 + PlantUML 1.2026.10 fora do repo) |
| 1 — Investigação | concluída (todos os rastros, 163 commits, diffs relevantes) |
| 2 — Matriz | concluída (este arquivo) |
| 3 — ADRs | concluída (16 ADRs, ADR-001 a ADR-016) |
| 4 — Índice | concluída (`docs/adrs/README.md`, 14 relações, 13 descartes) |
| 5 — HLD | concluída (`docs/HLD.md`, referência `683762f`) |
| 6 — C4 | concluída (`docs/c4/horalis-c1..c3.puml`, `-checkonly` com exit 0) |
| 7 — README | concluída |
| 8 — Validação | concluída; pendente apenas auditoria independente e integração na `main` (fora da autorização desta etapa) |
| Saneamento pós-auditoria (T-01 a T-09) | concluído na branch local; os pontos alterados nesta matriz estão em C06, C07, C09, C10, C14, C15 e na tabela de relações. Pendente auditoria incremental |

## Regra dos 3 Es

- **Estrutural**: afeta como o sistema é construído ou integrado.
- **Evidente**: há necessidade real de preservar o racional (alguém, inclusive um agente de IA, poderia desfazer ou repetir o erro sem ele).
- **Estável**: tem expectativa de durar; não é experimento com prazo nem ajuste rotineiro.

## Candidatos que viraram ADR

### C01 → ADR-001 — Monólito Laravel com telas Blade (sem front-end separado)

- **Escopo**: forma de construir a aplicação (um único deploy PHP/Laravel, views server-side).
- **Data/janela**: commits `c5c258b` e `92b00f0` em 2019-04-01; ata do kickoff em 2019-04-02. **Data adotada: 2019-04-01** (primeiro registro).
- **Hashes/caminhos**: `c5c258b` (`composer.json` com `laravel/framework 5.8.*`), `92b00f0` (remove `package.json`, `webpack.mix.js`, `resources/js/*`; mensagem "vamos de blade puro").
- **Rastros**: `contexto/atas/2019-04-02-kickoff-tecnico.md` §2 (Juliana Prado, 2019-04-02); `docs/ARQUITETURA.md` "Visão geral" (Rafael, 2019); `contexto/slack/arquitetura.md` 2021-02-17 10:03 ("a api mora no mesmo monolito").
- **Fatos**: projeto criado em Laravel 5.8; scaffold JS/Vue removido no mesmo dia; HEAD segue monólito Laravel 10 com Blade + API.
- **Motivos (R)**: time domina PHP/Laravel; prazo de 3 meses; telas são formulários/listagens.
- **Alternativas (R)**: Node + SPA React — descartada por falta de experiência e prazo.
- **Consequências (R/F)**: Rafael: "pode fazer sentido rever no futuro se houver app"; em 2021 a API do app entrou no mesmo monólito (F: `routes/api.php`).
- **Ausente (NI)**: nenhuma lacuna material de motivo.
- **Contradições**: o código (2019-04-01) antecede a ata (2019-04-02) — divergência de data, não de motivo.
- **3 Es**: E ✔ E ✔ E ✔ (vigente há 6+ anos). **Gerar ADR.** Status: Accepted. Relações: relates to ADR-009.

### C02 → ADR-002 — PostgreSQL como banco de dados

- **Data**: 2019-04-01 (`c5c258b`: `config/database.php` com default `pgsql`; `docker-compose.yml` com `postgres:11`). Ata 2019-04-02: "Banco: Postgres (o Rafael já deixou configurado)".
- **Fatos**: Postgres em todo o histórico (11 → 13 `ea99585` → 15 `3962b4f` → 16 `c83bd4a`); ADR-004 usou `search_path`/schemas do Postgres; ADR-015 avaliou RLS do Postgres.
- **Motivos**: **NI** — a ata só registra que estava configurado. **Alternativas**: **NI**.
- **3 Es**: E ✔ E ✔ (a tenancy de 2019 dependia de recurso específico do Postgres) E ✔. **Gerar ADR** com Needs Input. Status: Accepted.

### C03 → ADR-003 — Hospedagem em uma VPS única

- **Data**: 2019-04-02 (ata do kickoff, "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups").
- **Hashes/caminhos**: `48fa4b5` 2019-06-25 (`scripts/deploy.sh`, `scripts/crontab`); `e4cf1d5` (`scripts/supervisor/horalis-worker.conf`, worker na VPS); `cad4e26` 2021-06-08 remove os três.
- **Rastros**: ata kickoff §2; `docs/ARQUITETURA.md` "Infraestrutura"; Slack #arquitetura 2020-05-06 (disco da VPS a 85%), 2020-02-12 ("Postgres, que já fica apertado na VPS de tarde"), 2021-06-07 (VPS desliga dia 30).
- **Motivos**: **NI**. **Alternativas**: **NI**.
- **3 Es**: E ✔ E ✔ E ✔ (2 anos). **Gerar ADR.** Status: Superseded (by ADR-011).

### C04 → ADR-004 — Isolamento de clínicas por schema PostgreSQL (`clinica_<slug>`)

- **Data**: 2019-04-02 (ata). Implementação: `3b304c1` (05-06), `7a4da6a` (05-08), `797ec44` (05-10), `47031f4` (05-17).
- **Caminhos**: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant`.
- **Rastros**: ata kickoff §3; `docs/ARQUITETURA.md` "Banco de dados e clínicas"; Slack 2019-05-14; postmortem 2022-04-12.
- **Motivo (R)**: orientação do advogado (LGPD, dados sensíveis) — isolamento mais forte viável para que um erro de programação não exponha outra clínica.
- **Alternativa (R)**: banco único com `clinica_id` — descartada pelo risco de vazamento por consulta sem filtro.
- **Consequências (R/F)**: Rafael previu necessidade de migrar todos os schemas (F: `tenants:migrate`); evolução do comando (`6d40f5d`, `827eee1`, `d2bbdab`); postmortem: 380 schemas, 5h30 de migração, erro 500 em todas as clínicas em algum momento.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Superseded (by ADR-015). Relações: depends on ADR-002.

### C05 → ADR-005 — Lembretes enviados de forma síncrona por comando agendado

- **Data**: 2019-06-03 (Slack: Juliana "comando `lembretes:enviar` no cron a cada 10 min"; Rafael "por enquanto síncrono mesmo, são 3 clínicas"). Commit `2187466` 2019-06-04.
- **Caminhos**: `app/Console/Commands/EnviarLembretes.php`, `app/Console/Kernel.php`, `scripts/crontab`.
- **Rastros**: ata kickoff §2 ("Lembretes: comando agendado no cron"); Slack 2019-06-03; `docs/ARQUITETURA.md` "Lembretes".
- **Motivo (R)**: volume pequeno (3 clínicas). **Alternativas**: **NI**.
- **Consequências (R)**: 2020-02-11: execução de 14 min > intervalo de 10 min → lembretes duplicados/triplicados.
- **Contradição**: Slack diz "pronto" em 06-03; commit é de 06-04 (diferença de um dia; adotado o rastro como data da decisão).
- **3 Es**: ✔ ✔ ✔ (8 meses, até a escala quebrar). **Gerar ADR.** Status: Superseded (by ADR-006).

### C06 → ADR-006 — Fila Redis com worker dedicado para lembretes

- **Data**: 2020-02-12 (Slack, decisão de Rafael; commit `e4cf1d5` no mesmo dia).
- **Hashes**: `e4cf1d5`, `2fb26b9`, `d79772d` (vira `lembretes:enfileirar` + `withoutOverlapping`), `6252025`, `8142e75` (trava `Cache::add`).
- **Caminhos**: `docker-compose.yml`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`.
- **Motivos (R)**: duplicidade e lentidão do envio síncrono (SMTP lento à tarde); `withoutOverlapping` sozinho só atrasaria.
- **Alternativas (R)**: driver `database` (polling/lock no Postgres apertado; dúvida de schema), SQS (não estavam na AWS), `withoutOverlapping` isolado (paliativo).
- **Autoria da trava (R/F)**: Slack 2020-02-12 10:28–10:29 — Juliana pede a trava, Marcos sugere lock no cache; o commit `8142e75` (`Cache::add`) tem Juliana Prado como autora no Git.
- **Consequências (R)**: enfileirar passou a levar 3 s; nenhum duplicado em 2020-02-18; em 2022 os jobs ficaram no Redis e puderam ser reprocessados (postmortem).
- **Contradição**: Slack 2020-02-17 "worker rodando no container `worker`, com supervisor" × commit `e4cf1d5` que traz `scripts/supervisor/horalis-worker.conf` "na VPS". Registrado; a forma exata de produção em 2020 é NI.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: supersedes ADR-005.

### C07 → ADR-007 — Interface `CanalLembrete` para os canais de lembrete

- **Data**: 2020-03-10 (Slack; commit `850b301` no mesmo dia).
- **Caminhos**: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Providers/AppServiceProvider.php`.
- **Motivo (R)**: Helena: "um dia vai ter WhatsApp, deixa preparado".
- **Alternativas (R)**: job chamando o Twilio direto (rejeitada por Rafael na mesma mensagem); escolha do canal pela clínica nas configurações (pergunta da Juliana; Rafael: "por enquanto simples: um canal pra todo mundo, configurado no .env").
- **Consequências (R)**: 2023-09-12 — WhatsApp "entrou como mais uma implementação do `CanalLembrete`... quase não mexemos no job" (Marcos); "a interface de 2020 se pagou" (Juliana).
- **Vigência (F)**: a interface segue vigente no HEAD (`SmsTwilio`, `WhatsAppCloud`, `LogCanal`, `CanalComFallback`). A política de canal único por `LEMBRETES_CANAL` é histórica: terminou em `16d93d2` (2023-09-12), coberta pela ADR-016; ligada à ADR-008 enquanto vigorou.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted.

### C08 → ADR-008 — SMS via Twilio como canal de lembrete

- **Data**: 2020-03-10 (Slack). Commits `8aad430` (03-12), `ecca671` (03-16, default `LEMBRETES_CANAL=sms`), `4c4d6a8` (testes).
- **Caminhos**: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `.env.example`.
- **Motivo (R)**: pacientes não leem e-mail; faltas subiram a 22% (Odonto Vila Mariana, fev/2020).
- **Alternativas (R)**: continuar só no e-mail com melhor texto/horário (Marcos) — rejeitada; WhatsApp — "mais complicado"/"burocrático", adiado.
- **Ausente (NI)**: outros provedores de SMS avaliados; custo por mensagem ("te mando a planilha").
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: depends on ADR-007; amended by ADR-016.

### C09 → ADR-009 — API REST com versão na URL (`/api/v1`) no próprio monólito

- **Data**: 2021-02-17 (Slack). Commits `e75f608` (`routes/api.php` com `prefix('v1')`), `4f09b9c` (testes), produção em 2021-03-24 (Slack).
- **Motivos (R)**: app de loja não força atualização; não quebrar contrato; versão na URL é mais fácil de ver em log e rotear.
- **Alternativa (R)**: versão no header (Marcos) — rejeitada.
- **Fato (F)**: antes de 2021 o `routes/api.php` só tinha a rota de skeleton `GET /api/user` (`c5c258b`); "não havia API" refere-se à API do app do paciente.
- **Contradição**: `docs/ARQUITETURA.md` (2019) previa "API GraphQL"; o Slack de 2021 não menciona GraphQL. **NI**: se GraphQL foi avaliado em 2021.
- **Consequências (R)**: 2023-08-01 — app 3.0 continua em `/api/v1`, sem v2.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: relates to ADR-001.

### C10 → ADR-010 — Autenticação da API com tokens opacos do Sanctum

- **Data**: 2021-02-17 (Slack). Commits `4381c6b` (instala Sanctum; `personal_access_tokens` em `database/migrations/tenant`), `e75f608` (login por token, header `X-Clinica`).
- **Motivos (R)**: revogação simples (apagar a linha) — JWT stateless é difícil de revogar; pacote oficial do Laravel.
- **Alternativa (R)**: JWT com `tymon/jwt-auth` (+ blacklist ou token curto com refresh) — rejeitada.
- **Regra de 2021-02-18 (R)**: `personal_access_tokens` no schema da clínica; slug no login e header `X-Clinica`, com middleware ajustando o `search_path` antes do Sanctum (Rafael 15:20).
- **Fatos posteriores (F)**: `08fab1a` (2022-06-09) move a migration de `personal_access_tokens` de `database/migrations/tenant` para `database/migrations`; `9356b12` (2022-07-12) troca `['tenant.cabecalho', 'auth:sanctum']` por `['auth:sanctum', 'tenant']`; o slug continua no login. É emenda parcial pela ADR-015 (Sanctum e token opaco seguem); `config/sanctum.php` com `'expiration' => null` no HEAD.
- **NI**: política de expiração de tokens.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: relates to ADR-009; amended by ADR-015.

### C11 → ADR-011 — Migração da infraestrutura para a AWS

- **Data**: 2021-06-07 (Slack: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá"). Commits relacionados: `69b2887` (2021-05-11, `TrustProxies` `'*'`, `LOG_CHANNEL=stderr`), `cad4e26` (2021-06-08, remove script de deploy/crontab/supervisor da VPS), `d93c79b` (2021-06-15, serviço `scheduler` no compose).
- **Motivos**: **NI** (nenhum rastro explica). **Alternativas**: **NI**.
- **Fatos de produção (R, postmortem 2022)**: RDS (uma instância), duas instâncias atrás de balanceador, contêiner de worker, ElastiCache para fila e sessões, Sentry, deploy por pipeline.
- **Observação**: em 2020-02-12 Rafael disse que reveria SQS "se um dia a gente for pra lá"; após a migração a fila continuou em Redis — **NI** se SQS foi reavaliado.
- **3 Es**: ✔✔✔. **Gerar ADR** com Needs Input. Status: Accepted. Relações: supersedes ADR-003.

### C12 → ADR-012 — Anexos no S3 com URL pré-assinada

- **Data**: 2021-08-10 (Slack; commit `72295a3` no mesmo dia). Commits `1eec607`, `220dd2e` (comando de cópia), `6ac7756`, `e1f518b`; `d7a7363` remove o comando já executado.
- **Caminhos**: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- **Motivo (R)**: com duas instâncias, upload numa e download noutra → 404 (disco local).
- **Alternativas**: **NI** (só a decisão de Rafael está registrada; a alternativa imediata foi voltar a uma instância).
- **Consequências (R)**: ~41 mil arquivos copiados; duas instâncias de volta; arquivos locais apagados em 2021-08-19.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: relates to ADR-011.

### C13 → ADR-013 — Sessões no Redis

- **Data**: 2021-08-10 (Slack, mesma conversa, decisão separada: "no mesmo movimento a sessão vai pro Redis"). Commit `4e96d46` (2021-08-17).
- **Caminhos**: `config/session.php`, `config/cache.php`, `.env.example`.
- **Motivo (R)**: sessões em arquivo se perdiam ao trocar de instância. Redis "a gente já tem no ElastiCache".
- **Divergência F × R**: o commit também muda `CACHE_DRIVER` para `redis`; nenhum rastro fala de cache → **NI**.
- **Alternativas**: **NI**.
- **3 Es**: ✔✔✔. **Gerar ADR** (independente da ADR-012: outro recurso, outro mecanismo). Status: Accepted. Relações: depends on ADR-006; relates to ADR-012.

### C14 → ADR-014 — Criptografia de CPF e notas clínicas em nível de campo + `cpf_hash`

- **Data**: 2022-05-04 (resposta de Rafael à DPO: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação"). Recomendação da DPO em 2022-05-03.
- **Hashes**: `1be1d22` (casts `encrypted`), `98ff77d` (`cpf_hash` HMAC-SHA256), `1896d92` (conversão), `0b019de` (testes).
- **Caminhos**: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- **Motivos (R)**: unificação removeria a proteção da separação física; criptografia em repouso do RDS não protege contra acesso pela aplicação/consultas.
- **Alternativas (R)**: confiar só na criptografia de disco do RDS (rejeitada pela DPO); "criptografar depois" (não recomendado).
- **Condição da ata de 2022-05-20 (R/F)**: comprovados a implantação dos casts e do `cpf_hash` ("em produção desde 17/05") e a disponibilização do comando de conversão (`1896d92`). A ata deixa pendente "confirmar que o comando de conversão rodou em todos os schemas sem pendência" (Juliana Prado, prazo 2022-05-27).
- **NI**: conversão integral dos dados históricos em todos os schemas (a mensagem de 2022-06-27 confere contagens de tabelas após a cópia para o schema único, não a cifragem campo a campo); atualização do RIPD; gestão/rotação de chaves.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted.

### C15 → ADR-015 — Schema único com `tenant_id` e escopo global na aplicação

- **Data**: 2022-05-20 (ata da reunião de multi-tenancy). Commits `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7` (remove schema por clínica), `9356b12`.
- **Caminhos**: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Motivo (R, ata)**: migration roda uma vez só e o deploy deixa de ter estado misto.
- **Alternativas (R)**: (a) migrations em paralelo por schema; (b) um banco por clínica; (c) RLS do Postgres — todas descartadas com motivos na ata.
- **Divergência**: Slack #geral 2023-10-17 — Helena: "a unificação do banco foi pra economizar no RDS"; Thiago: "sim, a conta caiu bastante". Ata: economia "**Não foi motivo da escolha**". **Adotada a ata** (contemporânea, formal, registra o próprio decisor; a mensagem de 2023 é de memória, 17 meses depois, de quem não estava na reunião).
- **Divergência plano × implementação**: ata previa jobs com `tenant_id` no payload; `827b1b7` deixa o job só com `agendamentoId`.
- **Janela de migração (R)**: a conclusão da janela "de sábado" foi comunicada em 2022-06-27 (segunda-feira, Slack #arquitetura 09:10); a data da decisão continua 2022-05-20.
- **Emenda à ADR-010 (F)**: `08fab1a` e `9356b12` mudam o local da tabela de tokens e a seleção da clínica na API, sem trocar o Sanctum.
- **Consequência negativa observada (R)**: bug de fuso nos lembretes (2022-11-08) "veio na reescrita do comando na unificação".
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: supersedes ADR-004; depends on ADR-014; amends ADR-010.

### C16 → ADR-016 — WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS

- **Data**: 2023-09-12 (anúncio no Slack #geral; commit `16d93d2` no mesmo dia). Commits `174d1ba` (09-05), `e1dc55f` (09-06, opt-in), `0e38e8f` (09-19).
- **Caminhos**: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- **Motivos (R)**: piloto em 40 clínicas: faltas de 18% para 11%; SMS caro e menos lido.
- **Alternativas (R)**: ficar só no SMS; usar um BSP (cobra por mensagem sobre a Meta e é mais um intermediário com dado de paciente).
- **NI**: como o piloto foi operado (nenhum commit antes de 2023-09-05).
- **Fato relacionado**: `16d93d2` remove o `EmailCanal` da composição; `5b4aca3` apaga a classe em 2023-12-05.
- **3 Es**: ✔✔✔. **Gerar ADR.** Status: Accepted. Relações: amends ADR-008; depends on ADR-007.

## Candidatos descartados

| # | Candidato | Evidência | 3 Es | Motivo do descarte |
|---|-----------|-----------|------|--------------------|
| D1 | Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; Slack #geral 2023-05-09 a 2023-06-07 | Estável ✘ | Prova de conceito com prazo de duas semanas ("ok, mas é teste"), revertida por completo; nada ficou no sistema. Registrado aqui para que não seja reproposto sem os números do teste. |
| D2 | Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; Slack #geral 2023-01-10 | Estrutural ✘ | Ferramenta de formatação de código; não muda construção nem integração. |
| D3 | Ajuste de `timeout`/`tries`/`backoff` do job e do worker | `83763e2`; Slack #arquitetura 2024-03-12 | Estrutural ✘, Estável ✘ | Afinação operacional de parâmetros dentro da decisão de fila (ADR-006); valores mudam com o comportamento dos provedores. |
| D4 | Correção dos lembretes 3h adiantados (fuso) | `81c9949`; Slack #geral 2022-11-08 | Estrutural ✘ | Correção de bug; o racional cabe no commit/teste. |
| D5 | Remoção do `EmailCanal` e do mailhog | `5b4aca3`, `9ca4b39` | Evidente ✘ | Limpeza de código e serviço sem uso: desde `16d93d2` a fábrica só monta WhatsApp e SMS. A decisão estrutural está na ADR-016. |
| D6 | Upgrades de Laravel/PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; Slack 2023-07-05 | Evidente ✘ | Manutenção de versão dentro da mesma stack (ADR-001); sem escolha entre alternativas. |
| D7 | Upgrades de Postgres/Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | Evidente ✘ | Atualização de versão; a escolha da tecnologia está nas ADRs 002 e 006. |
| D8 | Microsserviço de agenda e API GraphQL (planos de 2019) | `docs/ARQUITETURA.md` "Próximos passos" (`fd9a487`, `dd800dc`) | Estável ✘ | Intenções nunca implementadas; nenhum commit. A divergência com a API REST está na ADR-009. |
| D9 | Evento `AgendamentoStatusAlterado` + listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Estrutural ✘ (nível de código) | Padrão de implementação interno; sem rastro nem alternativa. |
| D10 | Extração do serviço `Disponibilidade` | `e3b2252`, `8cd4f7d` | Estrutural ✘ | Refatoração interna. |
| D11 | Entrypoint que aguarda o Postgres e roda migrate/seed | `eff7ee9`; Slack 2025-03-11 | Estrutural ✘ | Conveniência do ambiente de desenvolvimento. |
| D12 | Regras de processo (sem deploy na sexta, congelamento de fim de ano, deploy fora do horário comercial) | Slack #arquitetura 2020-02-14, 2020-11-27, 2022-12-15; postmortem 2022-04-12; #geral 2024-12-13 | Estrutural ✘ | Processo de time, não arquitetura. |
| D13 | Adoção do Sentry | `2bc64ae` | Evidente ✘ | Ferramenta de observabilidade sem rastro de escolha ou alternativa; aparece no HLD como sistema externo. |

## Relações (fonte única para o Mermaid)

| De | Relação | Para |
|----|---------|------|
| ADR-001 | relates to | ADR-009 |
| ADR-004 | depends on | ADR-002 |
| ADR-006 | supersedes | ADR-005 |
| ADR-008 | depends on | ADR-007 |
| ADR-010 | relates to | ADR-009 |
| ADR-011 | supersedes | ADR-003 |
| ADR-012 | relates to | ADR-011 |
| ADR-013 | depends on | ADR-006 |
| ADR-013 | relates to | ADR-012 |
| ADR-015 | supersedes | ADR-004 |
| ADR-015 | depends on | ADR-014 |
| ADR-015 | amends | ADR-010 |
| ADR-016 | amends | ADR-008 |
| ADR-016 | depends on | ADR-007 |

Recíprocas exigidas: ADR-005 superseded by ADR-006; ADR-003 superseded by ADR-011; ADR-004 superseded by ADR-015; ADR-008 amended by ADR-016; ADR-010 amended by ADR-015.

Convenção adotada: "relates to" é simétrica e aparece nas duas ADRs do par; "depends on" aparece só na ADR dependente (não há termo inverso na lista do curso). O Mermaid tem uma seta por par, da ADR de origem para a de destino.
