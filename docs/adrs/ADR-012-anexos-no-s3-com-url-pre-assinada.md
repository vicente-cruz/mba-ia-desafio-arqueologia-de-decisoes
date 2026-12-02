---
status: Accepted
date: 2021-08-10
relates to:
  - "[ADR-011](ADR-011-migracao-da-infraestrutura-para-a-aws.md)"
  - "[ADR-013](ADR-013-sessoes-no-redis.md)"
---

# ADR-012 — Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **relates to:** [ADR-011 — Migração da infraestrutura para a AWS](ADR-011-migracao-da-infraestrutura-para-a-aws.md)
- **relates to:** [ADR-013 — Sessões no Redis](ADR-013-sessoes-no-redis.md)

## Contexto

Desde 2019 os anexos (exames e documentos) ficavam no disco local do servidor, em `storage/app/anexos`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`, "Anexos"; `33e9bfb`). Em 2021-08-09 Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download na outra (Juliana, Slack #arquitetura 2021-08-10 10:45). A segunda instância foi retirada.

## Opções consideradas

- Object storage S3 com URL pré-assinada (escolhida).
- Needs Input: as fontes não registram outras alternativas avaliadas (por exemplo, disco compartilhado entre instâncias). A única outra medida registrada é a provisória: voltar a uma instância só.

## Decisão

Rafael, 2021-08-10 11:05: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Thiago criou o bucket com bloqueio de acesso público e criptografia e uma role da aplicação só com put/get nele (Slack, 11:08 e 2021-08-12).

Implementação: disco `s3` e serviço S3 local no compose de desenvolvimento (`72295a3`); `app/Anexos/ArmazenamentoAnexos.php` grava em `tenants/{id}/agendamentos/{id}/{uuid}.{ext}` e gera URL temporária de 10 minutos, e `AnexoController` redireciona para ela (`1eec607`); comando `anexos:migrar-para-s3` para copiar os arquivos existentes (`220dd2e`, removido em `d7a7363` depois de executado).

## Consequências positivas

- Observadas (Slack 2021-08-18 e 2021-08-19): cerca de 41 mil arquivos copiados, duas instâncias de volta ao balanceador, upload e download testados alternando instâncias, arquivos locais apagados após conferência das contagens.
- Esperada (Rafael): o arquivo nunca fica público; o acesso é por URL que expira.

## Consequências negativas

- Correções posteriores: `Content-Type` dos anexos (`6ac7756`, 2021-08-24).
- Uma URL pré-assinada vale para quem a tiver até expirar (10 minutos em `ArmazenamentoAnexos::VALIDADE_MINUTOS`). Needs Input: as fontes não discutem esse trade-off.

## Evidências

- Commits: `33e9bfb` (2019-06-07, anexos no disco local), `72295a3` (2021-08-10), `1eec607` (2021-08-11), `220dd2e` (2021-08-12), `6ac7756` (2021-08-24), `e1f518b` (2021-09-14), `d7a7363` (2022-08-09).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` 2021-08-10 09:12–11:13, 2021-08-12, 2021-08-18 e 2021-08-19; `docs/ARQUITETURA.md` "Anexos".
