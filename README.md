# Horalis — arqueologia de decisões com IA

Este repositório é um fork de [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes). O objetivo do desafio é reconstruir as decisões arquiteturais da Horalis entre 2019 e 2025 e descrever a arquitetura atual, usando só o código, o histórico do git e os rastros deixados pelo time, sem inventar nada.

- **Enunciado original:** [README.md no commit base `683762f`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md). Também está disponível localmente com `git show 683762f:README.md`.
- **Base analisada:** `683762ff17c93179b597bb06c703a80d82d82d06`, conferida contra o upstream, com 163 commits e histórico linear. Nenhum arquivo fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` foi alterado.

## Onde está cada parte e ordem de leitura sugerida

| Ordem | Arquivo | O que é |
|-------|---------|---------|
| 1 | [docs/adrs/README.md](docs/adrs/README.md) | Índice das ADRs: linha do tempo, grafo Mermaid das relações e os 13 candidatos descartados, cada um com a justificativa pelos 3 Es |
| 2 | [docs/adrs/ADR-001-…](docs/adrs/ADR-001-monolito-laravel-com-paineis-blade.md) a [ADR-016-…](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | As 16 ADRs no formato MADR, em ordem cronológica |
| 3 | [docs/HLD.md](docs/HLD.md) | A arquitetura no HEAD: componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos |
| 4 | [docs/c4/horalis-c1.puml](docs/c4/horalis-c1.puml), [horalis-c2.puml](docs/c4/horalis-c2.puml), [horalis-c3.puml](docs/c4/horalis-c3.puml) | Diagramas C4 de contexto, containers e componentes (PlantUML com a biblioteca C4) |
| 5 | [docs/adrs/MAPEAMENTO.md](docs/adrs/MAPEAMENTO.md) | Artefato intermediário: a matriz de evidências de cada candidato (fatos, motivos, alternativas, lacunas e contradições). É útil para auditoria, mas não é necessário para quem só quer entender o sistema |

## Ferramentas usadas e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (modelo Claude Opus 5.5), numa única sessão de terminal | Agente executor. Rodou os comandos de git (`log`, `show`, `log -S`, `show --stat -M`), leu todos os rastros e o código do HEAD, montou a matriz de evidências e escreveu as ADRs, o índice, o HLD, os diagramas e este README. Também escreveu um script temporário de validação, mantido fora do repositório. |
| Python 3 (script temporário fora do repositório) | Validação determinística: quantidade e nomes das ADRs, numeração, ordem das datas, status, seções, existência dos hashes (`git cat-file -e`) e dos caminhos (`git log main -- <caminho>`), reciprocidade das relações e correspondência entre o Mermaid e os metadados. |
| Java (Eclipse Temurin 21.0.13.1) + PlantUML 1.2026.10 (`plantuml.jar` da release oficial), instalados fora do repositório | Compilação (`-checkonly`) e renderização em PNG para conferir visualmente os diagramas C4. |

Os plugins de ADR e C4 do curso não foram usados. O formato MADR, os status em inglês, a marcação `Needs Input` e a citação de commits seguiram diretamente o enunciado.

## Como a investigação foi organizada

1. **Preparação:** conferência de remotes, SHA da base contra o upstream (`git ls-remote`), clone completo (`--is-shallow-repository` = false, 163 commits), ancestralidade e criação da branch de trabalho.
2. **Rastros primeiro, começando por `contexto/LEIA-ME.md`.** O aviso da tech lead ("tratem este material como fonte, não como verdade absoluta") definiu o critério do trabalho. Depois vieram `docs/ARQUITETURA.md` (2019), a ata do kickoff, o postmortem de 2022, o e-mail da DPO, a ata da reunião de multi-tenancy e os dois canais do Slack.
3. **Histórico completo:** `git log --reverse` dos 163 commits e leitura dos corpos das mensagens (só os três reverts têm corpo). Os diffs foram lidos para cada commit que um rastro mencionava ou que mexia em estrutura: tenancy, filas, canais, API, S3, sessão, criptografia, unificação, WhatsApp e infraestrutura.
4. **Cruzamento:** para cada candidato, separei o que o commit prova (o quê e quando) do que o rastro afirma (por quê) e do que nenhuma fonte responde (`Needs Input`). O resultado está em [MAPEAMENTO.md](docs/adrs/MAPEAMENTO.md), revisado contra os commits antes de virar ADR.
5. **ADRs → índice → HLD → C4 → README**, nessa ordem. O HLD foi escrito a partir de uma leitura separada do HEAD (compose, Dockerfile, entrypoint, rotas, middleware, controllers, models, jobs, scheduler, migrations, config e testes), e não do histórico, para não apresentar como atual algo que já mudou. O C1 foi compilado assim que ficou pronto.
6. **Validação final** com o script e os comandos do fluxo do avaliador (detalhes no fim deste arquivo).

Critérios de julgamento aplicados:

- A data da ADR é a do primeiro registro da decisão nas fontes, desde que esteja dentro da janela entre a discussão e o último commit que a implementa.
- Decisões tomadas juntas, mas independentes, foram separadas: S3 para anexos e Redis para sessão (ADR-012 e ADR-013); interface de canal e SMS (ADR-007 e ADR-008).
- Experimentos revertidos, ajustes de parâmetro, correções de bug, upgrades e regras de processo foram descartados pelos 3 Es, e não registrados como ADR com status Rejected.
- Quando as fontes discordam, a ADR registra as duas versões e diz qual adotou. O caso central é o motivo da unificação do banco ([ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)): a ata de 2022 diz "deploy" e afirma que economia "não foi motivo"; o Slack de 2023 diz "economizar no RDS". Foi adotada a ata.

## Prompts utilizados

O trabalho foi conduzido por **um único prompt-mestre**, escrito pelo orientador do trabalho e colado no início da sessão do Claude Code. Ele é dividido em fases, e o agente seguiu cada fase como instrução. Não houve outros prompts humanos durante a execução. Abaixo estão três trechos literais desse prompt, cada um usado como instrução de uma etapa.

Trecho que definiu o papel e as regras de evidência (usado em todas as etapas):

```text
Atue como engenheiro de software especializado em arqueologia de decisões arquiteturais,
análise de sistemas legados, ADRs no formato MADR, HLD e diagramas C4.
[...]
- Não invente fatos, motivos, alternativas, datas, hashes, caminhos, consequências ou relações.
- Não confunda o que o código demonstra com o motivo histórico de sua implementação.
- Não transforme hipóteses em afirmações históricas.
- Utilize `Needs Input` para informações ausentes.
- Trate rastros como fontes potencialmente incompletas ou contraditórias.
```

Trecho da Fase 2, que gerou a matriz de evidências:

```text
Produza `docs/adrs/MAPEAMENTO.md` como artefato intermediário de investigação.
Para cada candidato, registre:
- Decisão candidata. - Escopo e granularidade. - Data ou janela temporal sustentada pelas fontes.
- Hashes e caminhos relevantes. - Rastros com data, autoria e localização.
- Fatos comprovados. - Motivos comprovados. - Alternativas efetivamente consideradas.
[...]
Não force candidatos inadequados para atingir a quantidade mínima.
Separe decisões independentes, mesmo quando implementadas juntas.
```

Trecho da Fase 8, que guiou a validação final:

```text
Para cada hash citado:
git cat-file -e "<hash>^{commit}"
Para cada caminho citado nas ADRs:
git log main --oneline -- "<caminho>"
Verifique também se cada evidência realmente sustenta a afirmação correspondente.
A existência de um hash, isoladamente, não comprova o conteúdo de uma ADR.
```

## Erros da IA que foram identificados e corrigidos

Os dois casos abaixo foram **identificados pelo próprio agente**, ao conferir hipóteses preliminares contra os diffs, antes de qualquer revisão humana. Até a entrega desta versão, nenhum erro havia sido apontado por orientador, auditor ou outra pessoa. A revisão independente ainda vai acontecer.

### 1. Uma ADR que não era decisão: "remoção do canal de e-mail"

- **Afirmação preliminar:** o commit `5b4aca3` (2023-12-05, "chore: remove canal de e-mail dos lembretes") seria uma decisão arquitetural própria, com o motivo marcado como Needs Input, porque nenhum rastro explica o abandono do e-mail.
- **Evidência que derrubou a hipótese:** o diff de `16d93d2` (2023-09-12) mostra que a nova `FabricaDeCanais` só monta `whatsapp` e `sms` e que o `AppServiceProvider` deixou de referenciar o `EmailCanal`. Antes disso, `ecca671` (2020-03-16) já tinha trocado o default de `LEMBRETES_CANAL` para `sms`. Em 2023-12-05 a classe já não era usada por nada.
- **Correção:** o candidato foi reclassificado como descarte (limpeza de código morto, item 5 do [índice](docs/adrs/README.md)). O fato foi registrado na [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md), com Needs Input sobre a ausência de discussão a respeito do e-mail.

### 2. Data errada na ADR do monólito

- **Afirmação preliminar:** a decisão pelo monólito Laravel + Blade seria datada de 2019-04-02, dia da ata do kickoff que a registra.
- **Evidência que denunciou o erro:** `c5c258b` ("projeto inicial (laravel 5.8)") e `92b00f0` ("remove frontend do skeleton, vamos de blade puro") são de **2019-04-01**, um dia antes da reunião. O enunciado define a janela da decisão a partir do primeiro registro nas fontes, e o último commit que a implementa também é de 2019-04-01. A data da ata ficaria fora dessa janela.
- **Correção:** a [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-paineis-blade.md) ficou com a data 2019-04-01, e a divergência entre o código e a ata foi registrada nas evidências (a ata continua sendo a fonte dos motivos). O mesmo cuidado foi aplicado à [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md), pois o Postgres já está configurado em `c5c258b`.

## Lacunas que ficaram em aberto

Os casos principais de `Needs Input` são o motivo da migração para a AWS ([ADR-011](docs/adrs/ADR-011-migracao-da-infraestrutura-para-a-aws.md)), o motivo da escolha do PostgreSQL e da VPS (ADRs [002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) e [003](docs/adrs/ADR-003-hospedagem-em-vps-unica.md)), a mudança do cache para Redis sem rastro ([ADR-013](docs/adrs/ADR-013-sessoes-no-redis.md)), se o GraphQL previsto em 2019 chegou a ser avaliado ([ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)) e a topologia atual de produção ([HLD §2.2](docs/HLD.md)). Nenhum desses pontos foi preenchido com suposição.

## Verificações executadas

- `python3` com o script temporário: 16 ADRs, numeração 001–016 sem buracos e em ordem de data, status válidos, seis seções em todas, 70 hashes existentes, 73 caminhos com histórico na `main`, relações recíprocas e 14 setas no Mermaid, que correspondem exatamente aos 14 pares declarados nos metadados.
- `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` com PlantUML 1.2026.10 e Java 21.0.13.1: código de saída 0. Um arquivo propositalmente inválido devolve 200, o que confirma que a checagem detecta erros.
- `git merge-base --is-ancestor 683762f HEAD` com código 0. `git diff --stat 683762f HEAD` sem nenhum arquivo fora do escopo permitido.
