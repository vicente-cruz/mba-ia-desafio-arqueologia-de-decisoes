# HLD — Horalis (estado atual)

- **Referência:** código no commit `683762ff17c93179b597bb06c703a80d82d82d06` (último commit da base; os commits seguintes desta branch só alteram documentação).
- **Escopo:** o que o código, a configuração e os testes do HEAD mostram. Infraestrutura de produção só aparece quando há rastro, e com a data do rastro.
- **Decisões:** as escolhas com ADR vigente estão linkadas. ADRs com status Superseded ([003](adrs/ADR-003-hospedagem-em-vps-unica.md), [004](adrs/ADR-004-isolamento-de-clinicas-por-schema-postgresql.md), [005](adrs/ADR-005-lembretes-enviados-sincronamente-por-comando-agendado.md)) descrevem o passado, não o sistema de hoje.
- **Atenção:** `docs/ARQUITETURA.md` é de 2019 e está desatualizado em pontos centrais (schema por clínica, VPS, lembrete por e-mail síncrono, anexos em disco local, sessão em arquivo, plano de GraphQL e de microsserviço). Use este HLD e as ADRs.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- oferecer à equipe das clínicas (admin, recepção, profissionais) um painel web para agenda, pacientes, agendamentos, anexos e lista de espera;
- oferecer ao app do paciente uma API versionada e estável para ver horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar lembretes automáticos das consultas por WhatsApp, com SMS como alternativa;
- manter os dados de cada clínica isolados num banco compartilhado, com os dados mais sensíveis (CPF e notas clínicas) criptografados em nível de campo.

Não foram encontrados no repositório SLAs, metas de desempenho ou de disponibilidade.

## 2. Arquitetura geral

Monólito Laravel 10 em PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-paineis-blade.md)) com três modos de execução a partir da mesma imagem:

| Processo | Comando | Papel |
|----------|---------|-------|
| `app` | `php-fpm` | atende HTTP: painel Blade (`routes/web.php`), API `/api/v1` (`routes/api.php`) e `/health` |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | processa os jobs de lembrete ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) |
| `scheduler` | `php artisan schedule:work` | dispara `lembretes:enfileirar` a cada 10 minutos |

Dependências de execução:

- **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), schema único com `tenant_id` nas tabelas de clínica ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md));
- **Redis** para fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)), sessão ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e cache;
- **armazenamento de objetos S3** para anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md));
- **serviços externos:** WhatsApp Cloud API da Meta e Twilio (SMS) para lembretes ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)); Sentry para erros.

```
navegador (equipe) ──HTTP──> nginx ──FastCGI──> app (PHP-FPM / Laravel) ──SQL──> PostgreSQL
app do paciente ────HTTP(S)/JSON /api/v1─┘                  │  └──> Redis (sessão, cache, fila)
                                                           └──> S3 (anexos; download por URL pré-assinada)
scheduler ──> lembretes:enfileirar ──> Redis (fila notificacoes) ──> worker ──> WhatsApp Cloud API / Twilio
app, worker, scheduler ──> Sentry (exceções)
```

### 2.1 Ambiente de desenvolvimento (comprovado no `docker-compose.yml`)

Sete serviços: `nginx` (`nginx:1.27.5-alpine`, porta 8080), `app` (imagem `horalis-app:dev` construída por `docker/Dockerfile`, `php:8.2.34-fpm-bookworm`), `worker`, `scheduler` (mesma imagem do `app`), `postgres` (`postgres:16.15-alpine`, bancos `horalis` e `horalis_test`), `redis` (`redis:7.2.16-alpine`) e `s3` (`adobe/s3mock:4.7.0`, porta 9090, bucket de desenvolvimento `horalis-anexos`; `AWS_ENDPOINT=http://s3:9090` e `AWS_PUBLIC_ENDPOINT=http://localhost:9090` no `.env.example`). O `app` só fica saudável depois de aguardar o Postgres e rodar `migrate` e `db:seed` (`docker/entrypoint.sh`); `worker` e `scheduler` esperam o `app` ficar saudável. Em desenvolvimento os canais de lembrete usam o driver `log` e o e-mail usa `MAIL_MAILER=log`. O nginx versionado escuta HTTP na porta 80 (`listen 80`, publicada como 8080); não há configuração de TLS no repositório.

### 2.2 Produção (somente o que os rastros afirmam)

- Postmortem de 2022-04-12: AWS, RDS PostgreSQL (uma instância), duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache (Redis) para fila e sessões, Sentry, deploy por pipeline que atualiza o código, roda as migrations e reinicia o worker ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-a-aws.md)).
- Slack 2021-08: bucket S3 com bloqueio de acesso público e criptografia, role da aplicação com put/get ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- Slack 2022-09-14: existe um ambiente de staging.
- **Needs Input:** topologia atual de produção (número de instâncias, uso de nginx, onde roda o scheduler), onde termina o TLS, nome do bucket de produção, pipeline de deploy, backups, regiões. Nada disso está versionado; os dados acima são de 2021–2022.

## 3. Componentes e responsabilidades

Componentes da base de código Laravel. A mesma imagem roda em `app`, `worker` e `scheduler`, mas cada processo executa uma parte diferente; a coluna "Processo" indica onde cada componente roda. O [C3](c4/horalis-c3.puml) detalha só o container `app`.

| Componente | Processo | Onde | Responsabilidade |
|------------|----------|------|------------------|
| Rotas web | `app` | `routes/web.php` | login/logout, agenda, agendamentos, anexos, pacientes, profissionais, lista de espera, `/health` |
| Rotas API v1 | `app` | `routes/api.php` | `POST /auth/token`; com `auth:sanctum` + `tenant`: horários, agendamentos (listar, criar/reagendar, cancelar) |
| Autenticação do painel | `app` | `app/Http/Controllers/Auth/LoginController.php`, guard `web` (sessão) | login por e-mail e senha de `User` |
| Autenticação da API | `app` | `laravel/sanctum`, `app/Http/Controllers/Api/V1/AuthController.php` | emite token opaco por dispositivo para `Paciente` ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)) |
| Identificação do tenant | `app` | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php` | define a clínica da requisição a partir do usuário ou do paciente autenticado |
| Isolamento por tenant | `app` (em `worker` e `scheduler` não há `TenantContext` ativo e o escopo não filtra; ver R1) | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` | escopo global `where tenant_id = ?` e preenchimento de `tenant_id` na criação ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)) |
| Controllers do painel | `app` | `app/Http/Controllers/*Controller.php` | casos de uso do painel, views Blade em `resources/views` |
| Controllers da API | `app` | `app/Http/Controllers/Api/V1/*`, `app/Http/Resources/AgendamentoResource.php` | casos de uso do app, respostas JSON ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)) |
| Disponibilidade | `app` | `app/Agenda/Disponibilidade.php` | no painel, verifica dia bloqueado e conflito ao criar agendamento (`diaBloqueado`, `conflita`); na API, calcula horários livres e verifica conflito (`horariosLivres`, `conflita`) |
| Modelos | `app`, `worker`, `scheduler` | `app/Models/*` | Eloquent: `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera` |
| Criptografia | `app` | casts `encrypted`, `app/Criptografia/HashCpf.php` | CPF e notas clínicas cifrados; `cpf_hash` HMAC-SHA256 para busca ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)) |
| Anexos | `app` | `app/Anexos/ArmazenamentoAnexos.php` | grava no disco `s3` e gera URL temporária de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Agendamento de tarefas | `scheduler` | `app/Console/Kernel.php` | `lembretes:enfileirar` a cada 10 minutos, `withoutOverlapping` |
| Enfileirador de lembretes | `scheduler` | `app/Console/Commands/EnfileirarLembretes.php` | seleciona agendamentos das próximas 24h por clínica e despacha um job por lembrete |
| Job de lembrete | `worker` | `app/Jobs/EnviarLembreteAgendamento.php` | fila `notificacoes`; 3 tentativas, timeout 30 s, backoff 30/120/300 s; monta a mensagem e chama o canal |
| Canais de lembrete | `worker` | `app/Lembretes/*` | `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canallembrete-para-canais-de-lembrete.md)); `FabricaDeCanais` monta `CanalComFallback` com `WhatsAppCloud` → `SmsTwilio` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)); `LogCanal` quando o driver é `log` |
| Eventos | `app` (listeners síncronos) | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*` | disparado por `Agendamento::alterarStatus` (mudança de status no painel; cancelamento e reagendamento pela API); listeners síncronos: registra no log; em cancelamento, marca entradas da lista de espera como avisadas e registra no log |
| Comandos de operação | sob demanda via `php artisan` (não agendados no `app/Console/Kernel.php`) | `app/Console/Commands/RelatorioFaltas.php`, `CriptografarDadosPacientes.php` | `relatorios:faltas {clinica} --mes=`; `pacientes:criptografar` (conversão de dados legados) |

## 4. Fluxos de requisição

### 4.1 Painel (equipe da clínica)

1. Navegador → nginx → PHP-FPM. Grupo `web`: cookies cifrados, sessão (Redis), CSRF.
2. `auth` exige usuário logado (`User`); `tenant` (`IdentificarTenant`) carrega o `Tenant` de `user.tenant_id` e o guarda no `TenantContext` (401 sem usuário, 403 sem tenant).
3. O controller consulta os models; o `TenantScope` acrescenta `tenant_id = <clínica>` a toda consulta Eloquent dos models com `BelongsToTenant`.
4. A resposta é uma view Blade. Upload de anexo grava no S3; `GET /anexos/{id}` redireciona para a URL pré-assinada.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`. O controller define o tenant pelo slug, valida a senha do `Paciente` e devolve `{token, tipo: "Bearer", paciente}` (422 para credenciais inválidas).
2. Demais rotas: `Authorization: Bearer <token>` → `auth:sanctum` (token em `personal_access_tokens`) → `tenant` (clínica do paciente dono do token) → controller. Limite de 60 requisições por minuto por usuário ou IP (`RouteServiceProvider`).
3. `POST /api/v1/agendamentos`: em transação, trava o profissional (`lockForUpdate`), verifica conflito (409 se ocupado) e se o horário está entre os livres (422 se não); com `reagendar_de`, cancela o agendamento anterior.
4. `DELETE /api/v1/agendamentos/{id}`: muda o status para cancelado, só para agendamentos do próprio paciente (404 para os demais).

### 4.3 Lembretes

1. `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição.
2. Para cada clínica, calcula "agora" no fuso da clínica (`tenants.timezone`) e seleciona agendamentos `agendado` ou `confirmado`, sem `lembrete_enviado_em`, com início nas próximas 24 horas (`config/lembretes.php`).
3. Para cada um, `Cache::add("lembretes:enfileirado:{id}", …, 1h)` impede reenfileirar; o job vai para a fila `notificacoes` no Redis.
4. O `worker` executa `EnviarLembreteAgendamento`: recarrega o agendamento, ignora se não estiver ativo ou já lembrado, monta a mensagem (inclui link de teleconsulta, se houver) e chama o `CanalComFallback`.
5. O fallback tenta WhatsApp (só se `aceita_whatsapp` e telefone) e, se não aceitar ou falhar, SMS (se houver telefone). Se nenhum canal enviar, lança `FalhaNoEnvioDoLembrete` e o job é retentado; esgotadas as tentativas, vai para `failed_jobs`.
6. Em sucesso, grava `lembrete_enviado_em`. A gravação acontece **depois** da chamada ao provedor: se o processo cair ou o job estourar o tempo entre o envio e o `save()`, a nova tentativa encontra `lembrete_enviado_em` vazio e envia de novo.

Limites da proteção contra duplicação (o código não garante entrega exatamente uma vez):

- `withoutOverlapping` impede duas execuções simultâneas do **comando** `lembretes:enfileirar`; não atua sobre os jobs já na fila.
- `Cache::add` com validade de **1 hora** impede reenfileirar o mesmo agendamento nessa janela. Depois dela, um agendamento ainda sem `lembrete_enviado_em` (job atrasado, falho ou em nova tentativa) pode ser enfileirado outra vez; a trava também se perde se o Redis for esvaziado.
- `lembrete_enviado_em` faz o job ignorar agendamentos já lembrados, mas só é gravado após o envio (item 6).
- Retentativas do job (3, com backoff) e do worker reenviam se o provedor aceitou a mensagem mas a resposta não chegou a tempo. Em 2024-03-11 isso gerou SMS repetidos (Slack #arquitetura 2024-03-12); os parâmetros foram ajustados em `83763e2`, sem mudar a ordem envio → registro.

## 5. Modelo de dados

Banco PostgreSQL, schema único (`public`), com `tenant_id` nas tabelas de clínica ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). A integridade referencial do tenant não é uniforme:

- **Sete tabelas com FK para `tenants`, criada pela migration de 2022-06-09** (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`): `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos` e `anexos`. A coluna é `nullable()` (risco R2).
- **`lista_espera`** tem FK própria para `tenants`, não nula, criada com a tabela (`database/migrations/2023_08_08_152000_create_lista_espera_table.php`).
- **`users`** tem `tenant_id` só com índice (`unsignedBigInteger('tenant_id')->index()` em `database/migrations/2014_10_12_000000_create_users_table.php`), sem chave estrangeira. O índice não impõe integridade referencial.

| Tabela | Conteúdo principal |
|--------|--------------------|
| `tenants` | clínica: `nome`, `slug` (único), `timezone` |
| `users` | equipe: `tenant_id`, `email` (único global), `password`, `papel` (`admin`, `recepcao`, `profissional`) |
| `profissionais`, `servicos` | profissionais (`ativo`) e serviços (`duracao_minutos`) |
| `disponibilidades` | faixas por profissional e dia da semana |
| `bloqueios` | dia ou intervalo (`data`, `data_fim`) sem atendimento, por profissional ou da clínica |
| `pacientes` | `nome`, `cpf` (texto cifrado), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por clínica), `senha` (hash, para o app), `aceita_whatsapp` |
| `agendamentos` | paciente, profissional, serviço, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `lembrete_enviado_em`, `link_teleconsulta`, `convenio`, `notas_clinicas` (cifrado) |
| `anexos` | `agendamento_id`, `caminho` no bucket (`tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}`), nome, tipo, tamanho |
| `lista_espera` | paciente, profissional/serviço opcionais, `data_desejada`, `avisado_em` |
| `personal_access_tokens` | tokens do Sanctum (`tokenable` = paciente), `last_used_at`, `expires_at` |
| `failed_jobs`, `password_resets` | tabelas de infraestrutura do Laravel |

Os arquivos de anexo ficam no bucket S3, não no banco. Redis guarda a fila, as sessões e o cache (incluindo as travas de enfileiramento).

## 6. Interfaces públicas

- **Painel web** (HTML, sessão + CSRF): `GET/POST /login`, `POST /logout`, `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `GET /pacientes`, `GET /pacientes/busca` (por CPF), `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais`, `GET /lista-espera`.
- **API do app, v1** (JSON, Bearer token) ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)): `POST /api/v1/auth/token`, `GET /api/v1/horarios?profissional_id&servico_id&data`, `GET /api/v1/agendamentos` (paginado, 20 por página), `POST /api/v1/agendamentos` (`profissional_id`, `servico_id`, `inicio`, `convenio?`, `reagendar_de?`), `DELETE /api/v1/agendamentos/{id}`.
- **Health check:** `GET /health` → `{"status":"ok"}` (callback com JSON estático, rota do grupo `web`).
- **Linha de comando:** `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar`.
- **Saídas para terceiros:** Graph API da Meta (`https://graph.facebook.com/{versão}/{phone_number_id}/messages`, mensagem de template) e API REST do Twilio (`/2010-04-01/Accounts/{sid}/Messages.json`), ambas por HTTPS com timeout de 10 s; S3 (API compatível); Sentry.

## 7. Escalabilidade

- **Instâncias HTTP:** a aplicação não guarda estado local — sessão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e arquivos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) — o que permite várias instâncias atrás de balanceador (duas em produção, segundo o postmortem de 2022).
- **Banco:** uma instância PostgreSQL compartilhada por todas as clínicas; uma migration roda uma única vez por deploy, independentemente do número de clínicas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Não há réplica de leitura, particionamento ou cache de consultas no código.
- **Lembretes:** o enfileiramento é leve (um job por lembrete) e o envio escala pelo número de workers; o compose sobe um worker. `withoutOverlapping` e a trava de 1 hora no cache reduzem o reenfileiramento, mas não garantem envio único (limites em §4.3).
- **Busca de pacientes:** por nome com `ilike '%termo%'`; por CPF por igualdade de `cpf_hash` (indexado). A avaliação de um buscador externo foi revertida (ver descartes no [índice de ADRs](adrs/README.md)).
- **Volume:** 900 clínicas ativas em 2025-02-03 (Slack #geral). Não foram encontrados números de carga, metas ou testes de desempenho.

## 8. Segurança

- **Autenticação:** equipe por sessão (`web`), pacientes por token opaco do Sanctum ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)); senhas com hash (casts `hashed`).
- **Isolamento entre clínicas:** escopo global por `tenant_id` nos models e middleware `IdentificarTenant` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)); coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` (pacientes, agenda, busca por CPF, anexos, cancelamento pela API, herança do tenant na criação) e `tests/Feature/Tenancy/IdentificarTenantTest.php`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados pela aplicação; CPF pesquisável apenas por HMAC com chave própria (`CPF_HASH_KEY`) ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)); `cpf`, `cpf_hash` e `senha` ocultos na serialização.
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, gerada depois de passar por `auth` e `tenant`.
- **Proteções do framework:** CSRF no painel, cookies cifrados, limite de 60 req/min na API. Em `app/Http/Middleware/TrustProxies.php` (HEAD), a propriedade `$proxies` não tem valor explícito (`protected $proxies;`) e os cabeçalhos `X-Forwarded-For`, `-Host`, `-Port`, `-Proto` e `X-Forwarded-AWS-ELB` estão configurados; isso não mostra quais proxies são confiáveis em produção (Needs Input). O curinga `'*'` (qualquer proxy) é histórico: entrou em `69b2887` (2021-05-11) e foi removido em `40d1dc9` (2023-07-11, upgrade para Laravel 10).
- **Autorização por papel:** o papel do usuário é armazenado e exibido, mas não foram encontradas policies, gates ou checagens de papel nas rotas e controllers (ver riscos).
- **Sentry:** `send_default_pii` desativado por padrão em `config/sentry.php`.

## 9. Observabilidade

- **Logs:** `LOG_CHANNEL=stderr` (`.env.example`). Eventos registrados: mudança de status de agendamento (`RegistrarMudancaDeStatus`), aviso à lista de espera, falha de canal no fallback (`warning`) e, com driver `log`, cada lembrete "enviado".
- **Erros:** exceções reportadas ao Sentry (`app/Exceptions/Handler.php`, `sentry/sentry-laravel` 4); `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`.
- **Jobs:** falhas definitivas em `failed_jobs`, reprocessáveis com `queue:retry` (usado no incidente de 2022).
- **Saúde:** o callback de `GET /health` (`routes/web.php`) devolve JSON estático e não faz sondagem explícita de banco, Redis ou S3. Como a rota está no grupo `web` (`RouteServiceProvider`), passa pelo `StartSession` (`app/Http/Kernel.php`), e a sessão usa Redis; o comportamento da requisição completa com o Redis indisponível não foi medido. Os healthchecks do compose cobrem Postgres, Redis e a inicialização do `app`.
- **Needs Input:** alertas, dashboards e métricas de produção. O postmortem de 2022 previa um alerta no Sentry e log de tempo por schema; não há como confirmar o que está ativo hoje.

## 10. Riscos

Riscos observados no código e nas fontes. Não há proposta de solução: o registro serve para orientar quem for decidir.

| # | Risco | Evidência |
|---|-------|-----------|
| R1 | **Vazamento entre clínicas fora do escopo global.** O `TenantScope` só filtra quando há `TenantContext` ativo; em comandos e jobs não há contexto, e `DB::table`/SQL cru não passam pelo escopo. A ata de 2022 previa "revisão obrigatória" desses usos, sem mecanismo visível no repositório. | `app/Tenancy/TenantScope.php`; `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table`; ata de 2022-05-20 |
| R2 | **Colunas `tenant_id` aceitam nulo** nas tabelas migradas em 2022; um registro sem tenant não aparece para ninguém sob escopo, mas aparece em consultas sem escopo. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` (`nullable()`) |
| R3 | **Papéis sem autorização aplicada:** qualquer usuário autenticado da clínica acessa todas as rotas do painel, apesar dos papéis admin/recepção/profissional. | `app/Models/User.php`, `app/Providers/AuthServiceProvider.php` sem policies, `routes/web.php` |
| R4 | **Tokens da API não expiram** (`'expiration' => null`); a revogação depende de apagar o token. | `config/sanctum.php` |
| R5 | **Chaves fixas no `.env.example`** (`APP_KEY` e `CPF_HASH_KEY`, esta comentada como "chave fixa de desenvolvimento"). Se reaproveitadas fora de desenvolvimento, comprometem a cifragem e o HMAC do CPF. Não há rotação de chave no código. | `.env.example` |
| R6 | **Dados pessoais em log** quando o canal usa driver `log`: telefone e texto do lembrete (nome do paciente, clínica, horário, profissional). | `app/Lembretes/Canais/LogCanal.php` |
| R7 | **Login do painel sem limite de tentativas** explícito. | `app/Http/Controllers/Auth/LoginController.php`, `routes/web.php` (apenas `guest`) |
| R8 | **Redis concentra fila, sessão, cache e travas**; uma indisponibilidade afeta login, painel e lembretes ao mesmo tempo. | `.env.example`, `config/session.php`, `config/cache.php`, `config/queue.php` |
| R9 | **Health check raso:** o callback de `/health` não verifica banco, Redis nem S3, então uma resposta ok não indica que essas dependências estão disponíveis; uma instância com banco ou S3 inacessível pode continuar no balanceador. A resposta com o Redis indisponível não foi medida (a rota passa pelo middleware de sessão). | `routes/web.php`, `app/Providers/RouteServiceProvider.php`, `app/Http/Kernel.php` |
| R10 | **Dependência de provedores de mensagem:** instabilidade do Twilio já gerou jobs presos e SMS repetidos (2024-03-11); o WhatsApp depende de template aprovado na Meta. O envio não é idempotente do lado do provedor, e `lembrete_enviado_em` só é gravado depois do envio (§4.3). | `contexto/slack/arquitetura.md` 2024-03-12; `app/Lembretes/*`; `app/Jobs/EnviarLembreteAgendamento.php` |
| R11 | **"Aviso" à lista de espera só registra em log e marca `avisado_em`**; nenhum canal de mensagem é acionado. Needs Input: se é o comportamento esperado. | `app/Listeners/AvisarListaEspera.php` |
| R12 | **Documentação antiga contradiz o sistema atual** (`docs/ARQUITETURA.md`, 2019), e a infraestrutura de produção não está versionada; agentes e pessoas novas podem tomar o documento como vigente. | `docs/ARQUITETURA.md`; seção 2.2 |
| R13 | **Banco único compartilhado** por todas as clínicas: operação pesada ou indisponibilidade atinge todas ao mesmo tempo; o limite de conexões do RDS já era preocupação em 2022. | ata de 2022-05-20; [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) |
