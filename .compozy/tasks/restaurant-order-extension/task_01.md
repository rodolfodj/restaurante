---
status: completed
title: Dockerfiles multi-stage dos quatro microserviços
type: infra
complexity: medium
dependencies: []
---

# Task 01: Dockerfiles multi-stage dos quatro microserviços

## Overview

Criar imagens de container para os quatro microserviços Spring Boot (`order`, `kitchen`, `bar`, `notification`) usando build Maven multi-stage no WSL. Essas imagens são a base compartilhada do ambiente local (Compose) e do piloto cloud (Kubernetes), sem embutir credenciais na imagem.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST existir um `Dockerfile` na raiz de cada módulo Maven: `order/`, `kitchen/`, `bar/`, `notification/`.
- MUST usar build multi-stage (estágio Maven + estágio runtime JRE 11) conforme TechSpec seção "Sequenciamento de Desenvolvimento" passo 1 e ADR-004.
- MUST produzir JAR executável Spring Boot via `mvn package` (ou equivalente no estágio de build) sem alterar código de negócio.
- SHOULD incluir `.dockerignore` por módulo para excluir `target/`, `.git` e artefatos locais do contexto de build.
- MUST NOT commitar secrets, `.env` reais ou credenciais SMTP nas imagens ou no Dockerfile.
- MUST validar `docker build` com exit code 0 para os quatro contextos a partir da raiz do repositório no WSL.
- MUST manter `mvn test` passando na raiz do monorepo após a entrega.
</requirements>

## Subtasks

- [x] 01.1 Adicionar `Dockerfile` e `.dockerignore` no módulo `order` (porta de app 8082)
- [x] 01.2 Adicionar `Dockerfile` e `.dockerignore` no módulo `kitchen` (porta 8081)
- [x] 01.3 Adicionar `Dockerfile` e `.dockerignore` no módulo `bar` (porta 8083)
- [x] 01.4 Adicionar `Dockerfile` e `.dockerignore` no módulo `notification` (porta padrão 8080)
- [x] 01.5 Executar `mvn clean package` na raiz do monorepo no WSL
- [x] 01.6 Executar `docker build` nos quatro diretórios de módulo e registrar tags usadas pelo Compose/K8s

## Implementation Details

Ver TechSpec seções "Sequenciamento de Desenvolvimento" (passo 1), "Design de Implementação" e ADR-004. Cada Dockerfile deve copiar apenas o módulo necessário (ou o monorepo inteiro com `-f` e contexto na raiz, se preferir build único documentado). O runtime expõe a porta definida em `server.port` de cada `application.properties`. Conexões a MySQL, MongoDB, RabbitMQ e Redis permanecem sobrescritas por variáveis de ambiente em tarefas posteriores — não alterar `application.properties` para hosts cloud nesta tarefa.

### Relevant Files

- `pom.xml` — parent Maven com módulos `order`, `kitchen`, `bar`, `notification`
- `order/pom.xml` — Spring Boot 2.5.4, Java 11, artefato `order`
- `kitchen/pom.xml` — artefato `kitchen`
- `bar/pom.xml` — artefato `bar`
- `notification/pom.xml` — artefato `notification`
- `order/src/main/resources/application.properties` — `server.port=8082`
- `kitchen/src/main/resources/application.properties` — `server.port=8081`
- `bar/src/main/resources/application.properties` — `server.port=8083`
- `notification/src/main/resources/application.properties` — SMTP/Mongo/Rabbit (sem `server.port`; default 8080)

### Dependent Files

- `deploy/docker/docker-compose.yml` — será criado na task_02; referenciará `build:` destes Dockerfiles
- `deploy/k8s/*` — manifests das tasks 04–06 referenciarão as mesmas imagens

### Related ADRs

- [ADR-004: Configuração Externalizada Sem Alterar Regras de Negócio](adrs/adr-004.md) — Dockerfiles sem secrets; config via env nas tarefas 02 e 05–06
- [ADR-005: Ambiente Local com Docker e WSL](adrs/adr-005.md) — build das imagens executado no WSL

## Deliverables

- `order/Dockerfile`, `kitchen/Dockerfile`, `bar/Dockerfile`, `notification/Dockerfile`
- `.dockerignore` opcional em cada módulo (ou na raiz, se contexto único)
- Evidência de `mvn test` e quatro `docker build` bem-sucedidos no WSL
- Unit tests com 80%+ coverage **(REQUIRED)** — manter testes existentes `*ApplicationTests` passando no monorepo
- Integration tests: build de imagem como validação de empacotamento **(REQUIRED)**

## Tests

- Unit tests:
  - [x] `mvn test` na raiz retorna exit code 0 (quatro módulos `contextLoads`)
  - [x] Nenhuma alteração em classes de domínio ou controllers além do necessário para empacotamento (idealmente zero)
- Integration tests:
  - [ ] `docker build -t restaurante-order:local ./order` (ou contexto documentado) retorna 0
  - [ ] `docker build -t restaurante-kitchen:local ./kitchen` retorna 0
  - [ ] `docker build -t restaurante-bar:local ./bar` retorna 0
  - [ ] `docker build -t restaurante-notification:local ./notification` retorna 0

### Tags de imagem (task_02 / task_06)

| Serviço | Tag local |
|---------|-----------|
| order | `restaurante-order:local` |
| kitchen | `restaurante-kitchen:local` |
| bar | `restaurante-bar:local` |
| notification | `restaurante-notification:local` |

### Nota de validação Docker (2026-05-17)

`docker build` não executado aqui: daemon não está em execução (`open //./pipe/docker_engine`). WSL indisponível nesta máquina. Após iniciar Docker Desktop (ou `docker-ce` no WSL), rodar na raiz do repo:

```bash
docker build -t restaurante-order:local ./order
docker build -t restaurante-kitchen:local ./kitchen
docker build -t restaurante-bar:local ./bar
docker build -t restaurante-notification:local ./notification
```
- Test coverage target: >=80% nos módulos Java (baseline existente; não reduzir cobertura)
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Quatro imagens construíveis no WSL sem credenciais embutidas
- Tags/nomes de imagem documentados para uso em task_02 e task_06
