---
status: Accepted
date: 2022-05-20
supersedes:
  - "[ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md)"
depends on:
  - "[ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)"
amends:
  - "[ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)"
---

# ADR-015 — Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **supersedes:** [ADR-004 — Isolamento das clínicas por schema PostgreSQL](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md)
- **depends on:** [ADR-014 — Criptografia de CPF e notas clínicas em nível de campo](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)
- **amends:** [ADR-010 — Autenticação da API com tokens opacos do Sanctum](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)

## Contexto

Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas de clínica, e as clínicas ainda não migradas ficaram com erro 500 ([ADR-004](ADR-004-isolamento-de-clinicas-por-schema-postgresql.md); `docs/postmortems/2022-04-12-deploy-travado.md`). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 cumpriu essa ação; Rafael definiu dois problemas a resolver: o tempo de migração cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023) e o deploy tem estado misto.

## Opções consideradas

Todas registradas na ata de 2022-05-20:

1. **(a) Manter um schema por clínica, migrando em paralelo** (protótipo de Juliana: 8 processos, de 5h30 para cerca de 50 minutos). Descartada: só reduz o tempo, que continua crescendo; o estado misto continua; o paralelismo é limitado pela carga do banco; índices em paralelo podem derrubar o desempenho (Thiago).
2. **(b) Um banco por clínica** (Thiago, "por completude"). Descartada: piora a migração (380 bancos) e complica custo e gestão de conexões; "o limite de conexões do RDS já é uma preocupação hoje".
3. **(c) Schema único com Row Level Security do Postgres** (Beatriz). Descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e ver outra clínica; o mesmo nos jobs) e ninguém do time domina RLS. "A ideia não é ruim em si e pode ser revisitada se o time ganhar experiência" (Rafael).
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (Rafael e Marcos). **Escolhida.**

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id` no schema único; uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant da requisição; o `tenants:migrate` deixa de existir e volta a ser `php artisan migrate`. Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

Condição: a unificação só começa depois da criptografia de campos pedida pela DPO ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).

Implementação: `396964c` (`app/Tenancy/BelongsToTenant.php`, `TenantScope.php`, `TenantContext.php`), `e75b0d0` (`app/Http/Middleware/IdentificarTenant.php`), `08fab1a` (migrations movidas para `database/migrations` + `tenant_id`), `f60eb60` (comando `UnificarSchemas`), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica), `9356b12` (na API, a clínica passa a vir do dono do token).

A conclusão da janela de migração "de sábado" foi comunicada em 2022-06-27, uma segunda-feira (Slack #arquitetura, 09:10: "janela de sábado concluída, contagens batendo em todas as tabelas"); a mensagem não traz a data da janela. A conferência foi de contagens por tabela, não da cifragem campo a campo.

Esta decisão **emenda** a [ADR-010](ADR-010-autenticacao-da-api-com-tokens-opacos-do-sanctum.md) só na regra de 2021-02-18: a tabela `personal_access_tokens` sai do schema da clínica para o schema único (`08fab1a`) e a clínica deixa de vir do header `X-Clinica` (`9356b12`). Os tokens opacos do Sanctum continuam.

## Consequências positivas

- Esperadas (ata): uma única execução de migration por deploy e fim do estado misto.
- Mitigação implementada: testes de isolamento entre clínicas em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` (`f61f605`, ampliados em `9356b12`), como pediram a ata e a DPO.
- Efeito colateral citado por Thiago na ata: menos conexões e metadados, "provavelmente dá para usar uma instância de RDS menor". **Não foi motivo da escolha** (ver divergência abaixo).

## Consequências negativas

- Risco registrado na ata: consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação prevista: testes e "revisão obrigatória". Needs Input: as fontes não mostram como essa revisão é garantida.
- A separação física deixa de existir, aumentando o peso de dados sensíveis em claro; mitigado pela [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md).
- Observada em 2022-11-08 (Slack #geral): lembretes saindo 3h adiantados porque a comparação de horário passou a usar o `now()` do Postgres em UTC; segundo Juliana, o bug "veio na reescrita do comando na unificação". Corrigido em `81c9949`.
- Needs Input: atualização do RIPD com a DPO, prevista "após a data definida".

## Evidências

- Commits: `396964c` (2022-06-07), `e75b0d0` (2022-06-08), `08fab1a` (2022-06-09), `f60eb60` (2022-06-14), `f61f605` (2022-06-21), `827b1b7` (2022-06-28), `9356b12` (2022-07-12), `d7a7363` (2022-08-09), `81c9949` (2022-11-08).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md` (redação de Marcos Teixeira); `docs/postmortems/2022-04-12-deploy-travado.md` ("Ações"); `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` 2022-05-20 e 2022-06-27; `contexto/slack/geral.md` 2022-11-08 e 2023-10-17.

### Divergência entre fontes sobre o motivo

- **Fonte A — ata de 2022-05-20 (Notion, redação de Marcos Teixeira, participantes Rafael, Juliana, Marcos, Thiago, Beatriz):** o motivo é o deploy (tempo de migração e estado misto). Sobre a economia: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Fonte B — Slack #geral, 2023-10-17:** Helena Duarte, montando a apresentação para o conselho: "a unificação do banco foi pra economizar no RDS"; Thiago: "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata (A).** Motivos: é contemporânea à decisão; é o registro formal da reunião que a tomou; traz a fala explícita do decisor sobre esse ponto exato. A mensagem de 2023 foi escrita 17 meses depois, por quem não participou da reunião, em conversa informal (`contexto/LEIA-ME.md`: "As pessoas falam de memória"). A resposta de Thiago confirma que o custo caiu, o que é compatível com o efeito colateral previsto na própria ata, não com o motivo. A queda de custo fica registrada como consequência relatada, não verificada nas fontes.

### Divergência entre plano e implementação

A ata previa que "os jobs carregam o `tenant_id` no payload". Em `827b1b7`, o job `EnviarLembreteAgendamento` passa a receber só o `agendamentoId`, e o tenant é obtido pela relação do agendamento. Registrado como fato; o porquê é Needs Input.
