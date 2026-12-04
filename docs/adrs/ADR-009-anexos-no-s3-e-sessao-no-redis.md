# ADR-009 — Anexos no S3 com URL temporária e sessão no Redis

- **Status:** Accepted
- **Data:** 2021-08-11
- **Supersedes:** [ADR-004](ADR-004-anexos-em-disco-local.md)
- **Relates to:** [ADR-008](ADR-008-migracao-para-aws.md)

## Contexto

Em 2021-08-10, Thiago subiu a segunda instância da aplicação atrás do balanceador. No mesmo dia, a Clínica Movimento relatou que um anexo "sumiu": o exame subido de manhã dava 404 quando aberto, e o problema era reproduzível uma vez sim, uma vez não. Juliana identificou a causa: o anexo ia para `storage/app/anexos`, disco local do servidor, e o upload caía numa instância e o download na outra. O mesmo valia para a sessão, que também estava em arquivo (`storage/framework/sessions`): trocando de instância, o usuário perdia a sessão e era deslogado.

## Decisão

Tirar a segunda instância até resolver, e no mesmo movimento: anexos passam a ir para o S3, com download por URL pré-assinada (`temporaryUrl`) expirando em poucos minutos, e o arquivo nunca fica público; a sessão vai para o Redis, que já existia no ElastiCache. Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação só com put/get nele, além do disco S3 e do comando para copiar o que já estava em `storage/app/anexos`. A sessão foi só `SESSION_DRIVER=redis`, usando a conexão que já existia.

## Opções consideradas

- **S3 + sessão no Redis (escolhida):** armazenamento compartilhado entre instâncias e sessão compartilhada.
- **Voltar para uma instância só (paliativo, aplicado na hora):** Rafael mandou tirar a segunda instância até resolver; não era a solução definitiva.

## Consequências

### Positivas

- Em 2021-08-18, os anexos foram copiados (cerca de 41 mil arquivos), a sessão foi para o Redis e as duas instâncias voltaram ao balanceador; testes de upload e download alternando instância passaram.
- Os arquivos locais foram conferidos e apagados em 2021-08-19.
- O S3 com URL temporária manteve o download com conferência de acesso e expiração curta.

### Negativas

- Dependência do S3 e de bucket/role gerenciados, além do Redis para sessão.
- Foi preciso um comando de migração dos arquivos existentes e conferência de contagens antes de apagar o disco local.

## Evidências

- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10) — "feat: disco s3 e serviço s3 local no compose".
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11) — "feat: anexos no s3 com url temporária".
- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17) — "feat: sessões no redis".
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php` — disco `s3`, caminho `tenants/{tenant_id}/agendamentos/{id}/...`, `temporaryUrl` com validade de 10 minutos.
- Arquivo: `config/filesystems.php` — disco `s3`.
- Arquivo: `config/session.php` — driver padrão `redis`.
- Arquivo: `docker-compose.yml` — serviço `s3` (s3mock) no ambiente de desenvolvimento.
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19) — relato do 404, diagnóstico, decisão e confirmação.
