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
| **Claude Code** (modelo Claude Opus 5.5), no terminal | Agente executor, nas duas rodadas. Na execução original, rodou os comandos de git (`log`, `show`, `log -S`, `show --stat -M`), leu todos os rastros e o código do HEAD, montou a matriz de evidências e escreveu as ADRs, o índice, o HLD, os diagramas e este README. Na rodada corretiva, aplicou as correções dos achados da auditoria, conferindo cada um nas fontes antes de editar. Também escreveu scripts temporários de validação, mantidos fora do repositório. |
| **ChatGPT Work** (GPT-6.2 Astra, esforço alto) | Auditor independente da versão `cefb124`. Produziu o relatório `Auditoria_Independente_Desafio10_Horalis.md` (fora do repositório), com a matriz dos 26 critérios e os achados T-01 a T-09. Não alterou o repositório. |
| Terminal WSL do aluno | Conferência humana de dois achados da auditoria (seção "Erros da IA"). |
| Python 3 (script temporário fora do repositório) | Validação determinística: quantidade e nomes das ADRs, numeração, ordem das datas, status, seções, existência dos hashes (`git cat-file -e`) e dos caminhos (`git log main -- <caminho>`), reciprocidade das relações e correspondência entre o Mermaid e os metadados, inclusive o tipo de cada seta. |
| Java (Eclipse Temurin 21.0.13.1) + PlantUML 1.2026.10 (`plantuml.jar` da release oficial), instalados fora do repositório | Compilação (`-checkonly`) e renderização em PNG para conferir visualmente os diagramas C4. |

Os plugins de ADR e C4 do curso não foram usados. O formato MADR, os status em inglês, a marcação `Needs Input` e a citação de commits seguiram diretamente o enunciado.

## Como o trabalho foi organizado

1. **Preparação:** conferência de remotes, SHA da base contra o upstream (`git ls-remote`), clone completo (`--is-shallow-repository` = false, 163 commits), ancestralidade e criação da branch de trabalho.
2. **Rastros primeiro, começando por `contexto/LEIA-ME.md`.** O aviso da tech lead ("tratem este material como fonte, não como verdade absoluta") definiu o critério do trabalho. Depois vieram `docs/ARQUITETURA.md` (2019), a ata do kickoff, o postmortem de 2022, o e-mail da DPO, a ata da reunião de multi-tenancy e os dois canais do Slack.
3. **Histórico completo:** `git log --reverse` dos 163 commits e leitura dos corpos das mensagens (só os três reverts têm corpo). Os diffs foram lidos para cada commit que um rastro mencionava ou que mexia em estrutura: tenancy, filas, canais, API, S3, sessão, criptografia, unificação, WhatsApp e infraestrutura.
4. **Cruzamento:** para cada candidato, separei o que o commit prova (o quê e quando) do que o rastro afirma (por quê) e do que nenhuma fonte responde (`Needs Input`). O resultado está em [MAPEAMENTO.md](docs/adrs/MAPEAMENTO.md), revisado contra os commits antes de virar ADR.
5. **ADRs → índice → HLD → C4 → README**, nessa ordem. O HLD foi escrito a partir de uma leitura separada do HEAD (compose, Dockerfile, entrypoint, rotas, middleware, controllers, models, jobs, scheduler, migrations, config e testes), e não do histórico, para não apresentar como atual algo que já mudou.
6. **Validação** com o script e os comandos do fluxo do avaliador; commit `cefb124` publicado na branch.
7. **Auditoria independente** (ChatGPT Work) sobre `cefb124`: 19 critérios aprovados, 5 reprovados e 2 não verificáveis integralmente (dependem da lista privada do avaliador), com nove achados confirmados (T-01 a T-09). O aluno conferiu dois deles no terminal.
8. **Rodada corretiva:** o Claude Code recebeu o prompt corretivo, leu o relatório, conferiu cada achado nas fontes originais e corrigiu só os pontos afetados (README, ADRs 002, 006, 007, 009, 010, 014 e 015, índice, matriz, HLD e diagramas C1–C3), sem refazer a investigação. As 16 ADRs, suas datas e status e os 13 descartes foram preservados. A nova versão vai para auditoria incremental.

Critérios de julgamento aplicados:

- A data da ADR é a do primeiro registro da decisão nas fontes, desde que esteja dentro da janela entre a discussão e o último commit que a implementa.
- Decisões tomadas juntas, mas independentes, foram separadas: S3 para anexos e Redis para sessão (ADR-012 e ADR-013); interface de canal e SMS (ADR-007 e ADR-008).
- Experimentos revertidos, ajustes de parâmetro, correções de bug, upgrades e regras de processo foram descartados pelos 3 Es, e não registrados como ADR com status Rejected.
- Quando as fontes discordam, a ADR registra as duas versões e diz qual adotou. O caso central é o motivo da unificação do banco ([ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)): a ata de 2022 diz "deploy" e afirma que economia "não foi motivo"; o Slack de 2023 diz "economizar no RDS". Foi adotada a ata.
- Uma mudança parcial numa regra de outra ADR é registrada como emenda (`amends`/`amended by`), não como associação genérica: a ADR-015 emenda a ADR-010 no local da tabela de tokens e na seleção da clínica, sem trocar o Sanctum.

## Prompts utilizados

Foram usados dois prompts, enviados em momentos diferentes. Os blocos abaixo são **excertos fiéis** de cada um; os textos completos são longos e estão omitidos onde aparece `[...]`.

| Prompt | Quem elaborou | Quem enviou | Agente que recebeu | Finalidade | Etapa |
|--------|---------------|-------------|--------------------|------------|-------|
| 1. Prompt especializado do Desafio 10 | Orientador do trabalho | Aluno | Claude Code (Claude Opus 5.5) | Conduzir toda a execução: investigação, matriz, ADRs, índice, HLD, C4, README e validação | Execução original (Fases 0 a 8), até `cefb124` |
| 2. Prompt de saneamento pós-auditoria | Orientador do trabalho | Aluno | Claude Code (Claude Opus 5.5) | Corrigir só os achados T-01 a T-09, preservar o que foi aprovado e revalidar | Rodada corretiva, depois da auditoria |

O prompt usado na auditoria independente (ChatGPT Work) não está disponível para este agente; só o relatório resultante. Por isso ele não é reproduzido aqui.

Excerto do prompt 1 (papel, regras de evidência e validação):

```text
Atue como engenheiro de software especializado em arqueologia de decisões arquiteturais,
análise de sistemas legados, ADRs no formato MADR, HLD e diagramas C4.
[...]
- Não invente fatos, motivos, alternativas, datas, hashes, caminhos, consequências ou relações.
- Não confunda o que o código demonstra com o motivo histórico de sua implementação.
- Não transforme hipóteses em afirmações históricas.
- Utilize `Needs Input` para informações ausentes.
- Trate rastros como fontes potencialmente incompletas ou contraditórias.
[...]
Produza `docs/adrs/MAPEAMENTO.md` como artefato intermediário de investigação.
[...]
Não force candidatos inadequados para atingir a quantidade mínima.
Separe decisões independentes, mesmo quando implementadas juntas.
[...]
Verifique também se cada evidência realmente sustenta a afirmação correspondente.
A existência de um hash, isoladamente, não comprova o conteúdo de uma ADR.
```

Excerto do prompt 2 (missão da rodada corretiva e exemplos de achados):

```text
# Desafio 10 — Arqueologia de Decisões — Saneamento incremental pós-auditoria
[...]
Sua missão é exclusivamente sanear esses achados, preservar as partes aprovadas e
revalidar os entregáveis afetados.
[...]
### T-06 — HLD: configuração atual de proxies
Corrija a afirmação obsoleta sobre confiança em qualquer proxy.
Descreva o conteúdo efetivo de `app/Http/Middleware/TrustProxies.php` no SHA da base.
[...]
### T-08 — C3: fronteira do container da aplicação
[...]
O C3 deve detalhar exclusivamente o container `app`, correspondente ao PHP-FPM representado no C2.
[...]
Se identificar uma divergência material entre um achado e as fontes, apresente a evidência
e não aplique mecanicamente uma correção comprovadamente incorreta.
Não declare resolvido um achado sem evidência.
```

## Erros da IA conferidos pelo aluno

Os dois casos abaixo são afirmações erradas do agente executor (Claude Code) na versão `cefb124`. Quem os identificou primeiro foi o **auditor independente** (ChatGPT Work), nos achados T-06 e T-03. Em 02/12/2026, o **aluno conferiu** os dois no terminal WSL com os comandos listados. As correções foram aplicadas depois, na rodada corretiva. A conferência humana da versão corrigida ainda não ocorreu; ela faz parte da auditoria incremental.

### Caso 1 — Configuração antiga de proxy apresentada como atual (T-06)

1. **Afirmação original incorreta:** `docs/HLD.md`, linha 147 de `cefb124`, dizia que o `TrustProxies` estava "configurado para qualquer proxy".
2. **Identificação inicial:** auditor independente, achado T-06.
3. **Conferência do aluno** (terminal WSL, 02/12/2026):

   ```bash
   git show 40d1dc9 -- app/Http/Middleware/TrustProxies.php
   git show 683762f:app/Http/Middleware/TrustProxies.php
   grep -n 'TrustProxies' docs/HLD.md
   ```

4. **Evidências:** o commit `40d1dc920a67d06ba275319ba5a08b52ea31e078` (11/07/2023) trocou `protected $proxies = '*';` por `protected $proxies;`. No SHA da base, a propriedade continua sem valor explícito. O HLD ainda descrevia a configuração anterior como vigente.
5. **Conclusão da conferência:** a afirmação do HLD não correspondia ao estado atual do código.
6. **Correção aplicada:** o [HLD §8](docs/HLD.md) agora descreve o arquivo como está no HEAD: `$proxies` sem valor explícito e os cabeçalhos encaminhados configurados. Também diz que isso não mostra quais proxies são confiáveis em produção (Needs Input). O curinga aparece só como histórico: entrou em `69b2887` (2021) e saiu em `40d1dc9` (2023).

### Caso 2 — Condição da DPO dada como integralmente cumprida (T-03)

1. **Afirmação original incorreta:** a ADR-014, na linha 38 de `cefb124`, dizia que a decisão "cumpriu a condição posta para a unificação".
2. **Identificação inicial:** auditor independente, achado T-03.
3. **Conferência do aluno** (terminal WSL, 02/12/2026):

   ```bash
   grep -n -C 5 'Cumpriu a condição' docs/adrs/ADR-014-*.md
   grep -Rni -C 5 -E 'casts|conversão' contexto/
   git show --stat 1896d92
   ```

4. **Evidências:**
   - A ata `contexto/atas/2022-05-20-reuniao-tenancy.md` (linhas 68–70) exige casts, hash e a conversão dos dados existentes em todos os schemas.
   - A linha 72 confirma que os casts e o `cpf_hash` estavam em produção desde 17/05, mas diz que ainda faltava confirmar a conversão sem pendências em todos os schemas.
   - A linha 78 registra essa confirmação como atividade pendente, atribuída a Juliana Prado.
   - O commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (17/05/2022) cria `app/Console/Commands/CriptografarDadosPacientes.php`. Ter o comando não prova que ele rodou em todos os dados.
5. **Conclusão da conferência:** a afirmação de cumprimento integral vai além do que as fontes mostram.
6. **Correção aplicada:** a [ADR-014](docs/adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) agora dá como comprovados só os casts, o `cpf_hash` e a disponibilização do comando de conversão. A conversão integral de todos os dados históricos em todos os schemas ficou como Needs Input. A ADR também registra que a mensagem de 27/06/2022 confere contagens de tabelas, não a cifragem campo a campo. A dependência da ADR-015 em relação à ADR-014 foi mantida.

### Autocorreções do executor (não conferidas pelo aluno)

Os dois casos abaixo foram percebidos pelo próprio agente durante a execução original, antes de qualquer revisão humana. Eles ficam registrados para completude e **não** substituem os casos acima.

- **Uma ADR que não era decisão:** a hipótese inicial era fazer uma ADR própria para a remoção do `EmailCanal` (`5b4aca3`). O diff de `16d93d2` mostrou que a `FabricaDeCanais` já só montava WhatsApp e SMS, e o candidato foi reclassificado como descarte (item 5 do [índice](docs/adrs/README.md)).
- **Data da ADR do monólito:** a data proposta era 2019-04-02, a da ata do kickoff. Os commits `c5c258b` e `92b00f0` são de 2019-04-01, e a [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-paineis-blade.md) adotou essa data, registrando a divergência. A auditoria observou que 2019-04-02 também seria defensável, porque a ata é a fonte formal da decisão.

## Lacunas que ficaram em aberto

Os casos principais de `Needs Input` são o motivo da migração para a AWS ([ADR-011](docs/adrs/ADR-011-migracao-da-infraestrutura-para-a-aws.md)), o motivo da escolha do PostgreSQL e da VPS (ADRs [002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) e [003](docs/adrs/ADR-003-hospedagem-em-vps-unica.md)), a mudança do cache para Redis sem rastro ([ADR-013](docs/adrs/ADR-013-sessoes-no-redis.md)), se o GraphQL previsto em 2019 chegou a ser avaliado ([ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url-para-o-app-do-paciente.md)) e a topologia atual de produção ([HLD §2.2](docs/HLD.md)). Nenhum desses pontos foi preenchido com suposição.

## Verificações executadas

Execução original:


- `python3` com o script temporário: 16 ADRs, numeração 001–016 sem buracos e em ordem de data, status válidos, seis seções em todas, 70 hashes existentes, 73 caminhos com histórico na `main`, relações recíprocas e 14 setas no Mermaid, que correspondem exatamente aos 14 pares declarados nos metadados.
- `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` com PlantUML 1.2026.10 e Java 21.0.13.1: código de saída 0. Um arquivo propositalmente inválido devolve 200, o que confirma que a checagem detecta erros.
- `git merge-base --is-ancestor 683762f HEAD` com código 0. `git diff --stat 683762f HEAD` sem nenhum arquivo fora do escopo permitido.
- Rodada corretiva: as mesmas verificações foram repetidas depois das correções (16 ADRs, hashes e caminhos dos documentos alterados, links, reciprocidade, Mermaid × metadados com tipo de relação, `-checkonly` com código 0, renderização em PNG conferida visualmente, `git merge-base --is-ancestor` com a base e com `cefb124`, diff fora do escopo vazio). Compilar um diagrama prova só a sintaxe; a coerência entre C1, C2, C3 e HLD foi conferida por leitura contra o código.
