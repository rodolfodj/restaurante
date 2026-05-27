---
status: completed
title: Stack local Docker Compose (WSL)
type: infra
complexity: medium
dependencies:
  - task_01
---

# Task 02: Stack local Docker Compose (WSL)

## Overview

Entregar a stack completa para desenvolvimento e smoke local via Docker Compose em `deploy/docker/`, subindo MySQL, MongoDB, RabbitMQ, Redis e os quatro microserviços com healthchecks e variáveis de ambiente alinhadas ao Spring Boot. Permite validar o fluxo E2E no WSL antes do deploy Kubernetes.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar `deploy/docker/docker-compose.yml` com serviços: `mysql`, `mongodb`, `rabbitmq`, `redis`, `order`, `kitchen`, `bar`, `notification`.
- MUST usar `build:` apontando para os Dockerfiles da task_01 com contexto correto.
- MUST publicar portas 8082 (order), 8081 (kitchen), 8083 (bar), 8080 (notification) no host WSL.
- MUST configurar `environment` com variáveis Spring para hosts de serviço Compose (`mysql`, `mongodb`, `rabbitmq`, `redis`) conforme TechSpec "Ambiente Local" e ADR-004/005.
- MUST incluir `depends_on` com **healthchecks** em MySQL, MongoDB e RabbitMQ antes dos apps subirem.
- MUST fornecer `deploy/docker/.env.example` sem secrets reais (placeholders SMTP, senhas DB).
- SHOULD expor portas de infra (3306, 27017, 5672, 6379) apenas para debug opcional.
- MUST NOT commitar arquivo `.env` com credenciais reais.
</requirements>

## Subtasks

- [x] 02.1 Criar estrutura `deploy/docker/` e `docker-compose.yml` com rede bridge única
- [x] 02.2 Definir serviços de infraestrutura com volumes e healthchecks
- [x] 02.3 Definir serviços de app com `build`, `environment` e ordem de subida
- [x] 02.4 Criar `.env.example` com todas as variáveis necessárias (DB, RMQ, Redis, SMTP)
- [x] 02.5 Validar `docker compose up --build -d` no WSL até todos os healthchecks healthy
- [x] 02.6 Confirmar que apps respondem nas portas 8080–8083 após subida completa

## Implementation Details

Ver TechSpec seções "Ambiente Local (Docker + WSL)", "Paridade local ↔ cloud" e "Pontos de Integração". Hostnames entre containers = nome do service Compose. Variáveis típicas: `SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/restaurante?...`, `SPRING_RABBITMQ_HOST=rabbitmq`, `SPRING_DATA_MONGODB_HOST=mongodb`, `SPRING_REDIS_HOST=redis`, `SPRING_MAIL_*` para notification. Exchange/filas RabbitMQ são criadas pelo app `order` (`RabbitConfiguration`); não é obrigatório declarar filas no Compose.

### Relevant Files

- `order/Dockerfile` — imagem order (task_01)
- `kitchen/Dockerfile`, `bar/Dockerfile`, `notification/Dockerfile` — imagens dos demais serviços
- `order/src/main/resources/application.properties` — datasource, redis, rabbit defaults
- `kitchen/src/main/resources/application.properties` — mongodb, rabbit
- `bar/src/main/resources/application.properties` — mongodb, rabbit
- `notification/src/main/resources/application.properties` — mail, mongodb, rabbit
- `order/src/main/java/com/br/restaurante/order/config/RabbitConfiguration.java` — nomes de filas e exchange

### Dependent Files

- `deploy/docker/README.md` — runbook detalhado na task_03
- `deploy/k8s/*` — mesmas variáveis de ambiente espelhadas em ConfigMap/Secret (task_05)

### Related ADRs

- [ADR-004: Configuração Externalizada](adrs/adr-004.md) — `.env` + `environment` no Compose
- [ADR-005: Ambiente Local com Docker e WSL](adrs/adr-005.md) — Compose exclusivo no WSL2

## Deliverables

- `deploy/docker/docker-compose.yml`
- `deploy/docker/.env.example`
- Stack local executável com `docker compose up --build -d` no WSL
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` na raiz continua passando
- Integration tests: healthchecks e conectividade HTTP **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz após mudanças retorna exit code 0
- Integration tests:
  - [ ] `docker compose config` valida YAML sem erro
  - [ ] Após `docker compose up --build -d`, `docker compose ps` mostra mysql/mongodb/rabbitmq healthy
  - [ ] `curl -s -o /dev/null -w "%{http_code}" http://localhost:8082/order` retorna 200 (GET lista vazia ou existente)
  - [ ] Containers `order`, `kitchen`, `bar`, `notification` em estado running após 3 minutos
  - [ ] Logs do `order` não mostram falha permanente de conexão MySQL/Rabbit após healthchecks
- Test coverage target: >=80%
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Stack completa sobe no WSL com um comando documentado
- Mesmas variáveis de ambiente documentadas para paridade com K8s (task_05)
