# Decisões arquiteturais da Horalis (2019–2023)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR cita os commits, arquivos e rastros em que se apoia; onde as fontes não respondem, está marcado **Needs Input**.

- Base analisada: `683762ff17c93179b597bb06c703a80d82d82d06`.
- Formato: MADR adaptado (status e data no front matter; relações no front matter e no bloco logo abaixo do título).
- Matriz de evidências e checkpoint da investigação: [MAPEAMENTO.md](MAPEAMENTO.md).
- Arquitetura vigente: [../HLD.md](../HLD.md).

## Linha do tempo

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-paineis-blade.md) | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-01 | relates to ADR-009 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-01 | — |
| [ADR-003](ADR-003-hospedagem-em-vps-unica.md) | Hospedagem em uma VPS única | Superseded | 2019-04-02 | superseded by ADR-011 |
| [ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md) | Isolamento das clínicas por schema PostgreSQL | Superseded | 2019-04-02 | superseded by ADR-015; depends on ADR-002 |
| [ADR-005](ADR-005-lembretes-enviados-sincronamente-por-comando-agendado.md) | Lembretes enviados de forma síncrona por um comando agendado | Superseded | 2019-06-03 | superseded by ADR-006 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | supersedes ADR-005 |
| [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md) | Interface `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 | — |
| [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) | SMS via Twilio como canal de lembrete | Accepted | 2020-03-10 | depends on ADR-007; amended by ADR-016 |
| [ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md) | API REST com versão na URL (`/api/v1`) para o app do paciente | Accepted | 2021-02-17 | relates to ADR-001, ADR-010 |
| [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md) | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 | relates to ADR-009; amended by ADR-015 |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md) | Migração da infraestrutura de produção para a AWS | Accepted | 2021-06-07 | supersedes ADR-003; relates to ADR-012 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | relates to ADR-011, ADR-013 |
| [ADR-013](ADR-013-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 | depends on ADR-006; relates to ADR-012 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Criptografia de CPF e notas clínicas em nível de campo, com hash do CPF | Accepted | 2022-05-04 | — |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | supersedes ADR-004; depends on ADR-014; amends ADR-010 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS | Accepted | 2023-09-12 | amends ADR-008; depends on ADR-007 |

Não foram encontradas decisões arquiteturais novas depois da ADR-016 (2023-09-12), inclusive em 2024 e 2025. Além de correções, testes, refatorações internas e ajustes de parâmetros e do ambiente de desenvolvimento, o período tem funcionalidades novas, como o aviso à lista de espera no cancelamento (`3f24942`), o reagendamento pelo app (`09c6423`) e o relatório de faltas (`da7e7f6`, `c9c0c54`). Elas estendem componentes e interfaces existentes (eventos de status, `/api/v1`, comandos Artisan), sem nova escolha estrutural (ver descartes abaixo).

## Grafo de relações

Setas cheias: `supersedes`, `amends` e `depends on`. Setas pontilhadas: `relates to` (simétrica; uma seta por par). Caixas cinzas: ADRs com status Superseded.

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel + Blade"]
    ADR002["ADR-002 PostgreSQL"]
    ADR003["ADR-003 VPS única"]
    ADR004["ADR-004 Schema por clínica"]
    ADR005["ADR-005 Lembretes síncronos no cron"]
    ADR006["ADR-006 Fila Redis + worker"]
    ADR007["ADR-007 Interface CanalLembrete"]
    ADR008["ADR-008 SMS via Twilio"]
    ADR009["ADR-009 API REST /api/v1"]
    ADR010["ADR-010 Tokens Sanctum"]
    ADR011["ADR-011 Migração para AWS"]
    ADR012["ADR-012 Anexos no S3"]
    ADR013["ADR-013 Sessões no Redis"]
    ADR014["ADR-014 Criptografia de campos"]
    ADR015["ADR-015 Schema único + tenant_id"]
    ADR016["ADR-016 WhatsApp + fallback SMS"]

    ADR004 -->|depends on| ADR002
    ADR006 -->|supersedes| ADR005
    ADR008 -->|depends on| ADR007
    ADR011 -->|supersedes| ADR003
    ADR013 -->|depends on| ADR006
    ADR015 -->|supersedes| ADR004
    ADR015 -->|depends on| ADR014
    ADR015 -->|amends| ADR010
    ADR016 -->|amends| ADR008
    ADR016 -->|depends on| ADR007
    ADR001 -.->|relates to| ADR009
    ADR010 -.->|relates to| ADR009
    ADR012 -.->|relates to| ADR011
    ADR013 -.->|relates to| ADR012

    classDef superseded fill:#e0e0e0,stroke:#808080,color:#404040;
    class ADR003,ADR004,ADR005 superseded;
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es — a decisão precisa ser **estrutural** (afeta como o sistema é construído ou integrado), **evidente** (há racional que precisa ser preservado para quem vier depois) e **estável** (tem expectativa de durar). Basta falhar em um.

| # | Candidato | Evidência | Por que não é ADR (3 Es) |
|---|-----------|-----------|--------------------------|
| 1 | Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` e os reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` 2023-05-09 a 2023-06-07 | **Não é estável.** Foi um teste com prazo de duas semanas ("ok, mas é teste. duas semanas e a gente decide", Rafael), revertido por completo; nada ficou no código. O resultado está aqui para não ser reproposto sem considerar os números: mais um serviço para manter (índice, reindexação, backup, alerta), ganho pequeno para o volume (maior clínica com uns 30 mil pacientes), perda de atualizações quando o Meilisearch reiniciou (2023-05-24). |
| 2 | Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` 2023-01-10 | **Não é estrutural.** Ferramenta de formatação de código; não altera componentes, integrações nem a forma de executar o sistema. |
| 3 | Ajuste de `timeout`, `tries` e `backoff` do job de lembrete e do worker | `83763e2`; `contexto/slack/arquitetura.md` 2024-03-12 | **Não é estrutural nem estável.** Afinação de parâmetros dentro da decisão de fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)); os valores dependem do comportamento dos provedores e tendem a mudar. |
| 4 | Correção dos lembretes saindo 3h adiantados (fuso horário) | `81c9949`; `contexto/slack/geral.md` 2022-11-08 | **Não é estrutural.** Correção de bug; o racional cabe no commit e no teste com relógio fixo. Registrado como consequência negativa na [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). |
| 5 | Remoção do `EmailCanal` e do mailhog | `5b4aca3` (2023-12-05), `9ca4b39` (2024-06-11) | **Não é evidente como decisão própria.** Desde `16d93d2` a `FabricaDeCanais` só monta WhatsApp e SMS; os commits apagam código e serviço sem uso. A mudança estrutural está na [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md). |
| 6 | Upgrades de Laravel e PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` 2023-07-05 | **Não é evidente.** Manutenção de versão dentro da mesma stack ([ADR-001](ADR-001-monolito-laravel-com-paineis-blade.md)), sem escolha entre alternativas nem racional a preservar. |
| 7 | Upgrades de PostgreSQL e Redis no compose | `ea99585`, `3962b4f`, `c83bd4a` | **Não é evidente.** Atualização de versão; a escolha das tecnologias está nas ADRs [002](ADR-002-postgresql-como-banco-de-dados.md) e [006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md). |
| 8 | Microsserviço de agenda e API GraphQL (planos de 2019) | `docs/ARQUITETURA.md`, "Próximos passos" (`fd9a487`, `dd800dc`) | **Não é estável** (nunca existiu): intenções sem nenhum commit de implementação. A divergência com a API REST está registrada na [ADR-009](ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md). |
| 9 | Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural** no nível de arquitetura: padrão de implementação interno ao monólito, síncrono, sem rastro de discussão ou alternativa. |
| 10 | Extração do serviço `Disponibilidade` | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural.** Refatoração interna para reaproveitar regra entre painel e API. |
| 11 | Entrypoint do contêiner aguarda o Postgres e roda migrate e seed | `eff7ee9`; `contexto/slack/arquitetura.md` 2025-03-11 | **Não é estrutural** para o sistema: conveniência do ambiente de desenvolvimento. |
| 12 | Regras de processo de deploy (sem deploy na sexta, congelamento de fim de ano, deploy fora do horário comercial) | `contexto/slack/arquitetura.md` 2020-02-14, 2020-11-27, 2022-12-15; `docs/postmortems/2022-04-12-deploy-travado.md` ("Ações"); `contexto/slack/geral.md` 2024-12-13 | **Não é estrutural.** Processo de time, não arquitetura do sistema. |
| 13 | Adoção do Sentry | `2bc64ae` (2019-09-10), `4e03756` (2024-09-24) | **Não é evidente.** Integração de ferramenta de observabilidade sem rastro de escolha ou alternativa; aparece no [HLD](../HLD.md) como sistema externo. |
