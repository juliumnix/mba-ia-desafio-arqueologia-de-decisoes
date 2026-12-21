# Decisões arquiteturais da Horalis

Reconstrução das decisões arquiteturais da Horalis de 2019 a 2025, a partir do código, do histórico do git, do documento de arquitetura de 2019, do postmortem de 2022 e dos rastros exportados em `contexto/`. Cada ADR trata de uma única decisão, segue o formato MADR e cita pelo menos um commit e um arquivo como evidência. O que as fontes não respondem está marcado como **Needs Input** na ADR correspondente, em vez de uma resposta inventada.

## Linha do tempo

| Nº | ADR | Status | Data |
|----|-----|--------|------|
| 001 | [Monólito em PHP com Laravel e telas em Blade, sem front-end separado](ADR-001-monolito-laravel-blade.md) | Accepted | 2019-04-02 |
| 002 | [Um schema por clínica no PostgreSQL](ADR-002-schema-por-clinica.md) | Superseded | 2019-05-08 |
| 003 | [Lembrete por e-mail enviado de forma síncrona pelo comando agendado](ADR-003-lembrete-sincrono-por-email.md) | Superseded | 2019-06-04 |
| 004 | [Anexos de agendamento em disco local do servidor](ADR-004-anexos-em-disco-local.md) | Superseded | 2019-06-07 |
| 005 | [Lembretes assíncronos com fila Redis e worker dedicado](ADR-005-lembretes-assincronos-fila-redis.md) | Accepted | 2020-02-12 |
| 006 | [Interface CanalLembrete e SMS via Twilio](ADR-006-interface-canal-lembrete-sms.md) | Accepted | 2020-03-10 |
| 007 | [API REST versionada /api/v1 com autenticação Sanctum](ADR-007-api-v1-sanctum.md) | Accepted | 2021-02-17 |
| 008 | [Migração da VPS para a AWS (RDS, ElastiCache, aplicação e worker)](ADR-008-migracao-para-aws.md) | Accepted | 2021-06-07 |
| 009 | [Anexos no S3 com URL temporária e sessão no Redis](ADR-009-anexos-no-s3-e-sessao-no-redis.md) | Accepted | 2021-08-11 |
| 010 | [Criptografia de campo de CPF e notas clínicas, com hash para busca por CPF](ADR-010-criptografia-de-campo-cpf-e-notas.md) | Accepted | 2022-05-10 |
| 011 | [Schema único com `tenant_id` e escopo global na aplicação](ADR-011-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 012 | [Upgrade para Laravel 10 e PHP 8.2](ADR-012-upgrade-laravel-10-php-82.md) | Accepted | 2023-07-11 |
| 013 | [WhatsApp como canal principal dos lembretes, com fallback para SMS](ADR-013-whatsapp-canal-principal-com-fallback.md) | Accepted | 2023-09-12 |

## Relações entre as ADRs

```mermaid
flowchart LR
    ADR005 -- supersedes --> ADR003
    ADR011 -- supersedes --> ADR002
    ADR009 -- supersedes --> ADR004
    ADR011 -- depends on --> ADR010
    ADR010 -- relates to --> ADR011
    ADR006 -- relates to --> ADR005
    ADR013 -- amends --> ADR006
    ADR007 -- relates to --> ADR002
    ADR009 -- relates to --> ADR008
```

As relações declaradas nos metadados das ADRs são exatamente as do diagrama acima: ADR-005 substitui ADR-003; ADR-011 substitui ADR-002 e depende de ADR-010 (ADR-010 aponta de volta para ADR-011 como relacionada); ADR-009 substitui ADR-004; ADR-006 se relaciona com ADR-005; ADR-013 emenda ADR-006 (ADR-006 é emendada por ADR-013); ADR-007 se relaciona com ADR-002; ADR-009 se relaciona com ADR-008.

## Candidatos avaliados que não viraram ADR

A regra dos 3 Es diz que uma decisão só pede ADR se for **estrutural** (muda a forma do sistema), **evidente** (visível para quem trabalha no sistema) e **estável** (não muda toda semana). Cada candidato abaixo foi avaliado por essa regra e ficou de fora.

### 1. Busca de pacientes com Laravel Scout + Meilisearch (PoC, revertida em 2023-06-06)

- **Evidência:** commits `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16, "feat: busca de pacientes com scout (poc)") e `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06, Revert "feat: busca de pacientes com scout (poc)"); rastro em `contexto/slack/geral.md` (2023-05-09 a 2023-06-06).
- **Por que não virou ADR:** era um teste de duas semanas, não uma decisão arquitetural. Não é estável: foi revertido em três reverts em 2023-06-06, com o Scout, o Meilisearch do compose e a busca nova saindo do código. Uma ADR registraria uma decisão vigente; aqui o resultado do teste foi justamente não adotar.

### 2. Troca do php-cs-fixer pelo Pint (2023-01-10)

- **Evidência:** commits `d179407` (2023-01-10, "chore: troca php-cs-fixer pelo pint") e `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf` (2023-01-10, "style: aplica o pint em todo o código"); arquivo `pint.json`.
- **Por que não virou ADR:** ferramenta de formatação de código. Não é estrutural: não muda componentes, dados, comunicação ou segurança do sistema. É uma convenção de estilo, não uma decisão de arquitetura.

### 3. Ajuste de timeout, tentativas e backoff dos jobs de lembrete (2024-03-12)

- **Evidência:** commit `83763e2beb4958222488dd3b5d155b52557f7e02` (2024-03-12, "chore: ajusta timeout, tries e backoff dos jobs"); arquivo `app/Jobs/EnviarLembreteAgendamento.php`; rastro em `contexto/slack/arquitetura.md` (2024-03-12).
- **Por que não virou ADR:** ajuste operacional de parâmetros (`$timeout = 30`, `$tries = 3`, backoff 30/120/300) dentro de uma decisão já registrada (ADR-005). Não é estrutural nem estável: parâmetros de operação mudam conforme o comportamento observado em produção.

### 4. Lista de espera (2023-08-08)

- **Evidência:** commit `7af58abf012b8f26dfcfed9a7c6414b28f8928ed` (2023-08-08, "feat: lista de espera"); arquivo `app/Models/ListaEspera.php`.
- **Por que não virou ADR:** é uma funcionalidade de produto (avisar a lista de espera quando um agendamento é cancelado), não uma decisão de arquitetura. Não muda a forma do sistema: usa os modelos, a fila e os canais já existentes.

### 5. Relatório de faltas por profissional (2024-02-06)

- **Evidência:** commit `da7e7f6b427953a6e06ebde96380d3af810e8373` (2024-02-06, "feat: comando de relatório de faltas").
- **Por que não virou ADR:** funcionalidade de relatório, não decisão estrutural. Não cria componente, não muda dados nem comunicação entre partes do sistema.

### 6. Hotfix de fuso horário nos lembretes (2022-11-09)

- **Evidência:** commit `81c99499d36a0cbb4dc1c738d5670afddbe0ec27` (2022-11-09, "fix: lembretes saindo 3h adiantados"); rastro em `contexto/slack/geral.md` (2022-11-08).
- **Por que não virou ADR:** correção de bug — a comparação de horário era feita em UTC enquanto o agendamento estava em horário de Brasília. Corrigir um erro de implementação não é uma decisão arquitetural, e a correção não é estável como escolha de desenho: é o comportamento correto do que já estava decidido.
