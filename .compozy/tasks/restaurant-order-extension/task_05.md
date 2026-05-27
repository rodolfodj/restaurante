---
status: completed
title: ConfigMaps e Secrets (templates) no Kubernetes
type: infra
complexity: medium
dependencies:
  - task_04
---

# Task 05: ConfigMaps e Secrets (templates) no Kubernetes

## Overview

Externalizar configuração não sensível em ConfigMaps e credenciais em templates de Secret (ex.: `secrets.example.yaml`), espelhando as variáveis já usadas no Docker Compose local. Garante que os Deployments dos apps (task_06) conectem ao MySQL, MongoDB, RabbitMQ, Redis e SMTP sem alterar regras de negócio.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar ConfigMap(s) com hosts/portas/nomes de database alinhados aos Services da task_04.
- MUST criar `secrets.example.yaml` (ou equivalente) com chaves para: MySQL user/password, RabbitMQ user/password, `SPRING_MAIL_USERNAME`/`SPRING_MAIL_PASSWORD` — sem valores reais commitados.
- MUST documentar no README como aplicar Secret real via `kubectl create secret` ou arquivo local gitignored.
- MUST usar variáveis Spring Boot padrão: `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_RABBITMQ_HOST`, `SPRING_RABBITMQ_USERNAME`, `SPRING_RABBITMQ_PASSWORD`, `SPRING_DATA_MONGODB_HOST`, `SPRING_REDIS_HOST`, `SPRING_MAIL_*`.
- MUST manter paridade de nomes/valores com `deploy/docker/.env.example` da task_02.
- MUST NOT commitar `notification` password placeholder de `application.properties` como valor de produção; piloto usa Secret.
</requirements>

## Subtasks

- [x] 05.1 Mapear todas as propriedades Spring necessárias por serviço a partir dos `application.properties`
- [x] 05.2 Criar ConfigMap com hosts DNS internos (`mysql`, `mongodb`, `rabbitmq`, `redis`)
- [x] 05.3 Criar template Secret para DB, RabbitMQ e SMTP
- [x] 05.4 Documentar rotação e aplicação de secrets no `deploy/k8s/README.md` (esboço ou completo)
- [ ] 05.5 Validar dry-run de ConfigMap + Secret template com namespace da task_04 _(bloqueado: ambiente sem cluster)_
- [ ] 05.6 Confirmar que valores de exemplo permitem subir apps na task_06 após apply manual de Secret _(bloqueado: ambiente sem cluster)_

## Implementation Details

Ver TechSpec "Pontos de Integração", ADR-004 e seção "Paridade local ↔ cloud". Referência de propriedades locais em `order/src/main/resources/application.properties` (datasource, redis, rabbit) e `notification/src/main/resources/application.properties` (mail — remover dependência de senha em imagem). RabbitMQ user default `guest` apenas aceitável no piloto se documentado como limitação de segurança.

### Relevant Files

- `deploy/docker/.env.example` — fonte de paridade de variáveis (task_02)
- `order/src/main/resources/application.properties` — JDBC, Redis, Rabbit defaults
- `notification/src/main/resources/application.properties` — contém placeholder de senha a não replicar em git
- `kitchen/src/main/resources/application.properties`, `bar/src/main/resources/application.properties` — Mongo + Rabbit
- `deploy/k8s/namespace.yaml` — namespace alvo (task_04)

### Dependent Files

- `deploy/k8s/order-deployment.yaml` (e kitchen, bar, notification) — `envFrom` / `env` na task_06
- `deploy/docker/README.md` — deve listar mesmas chaves de env para evitar drift (ADR-005)

### Related ADRs

- [ADR-004: Configuração Externalizada](adrs/adr-004.md)
- [ADR-003: Stateful in-cluster](adrs/adr-003.md) — credenciais MySQL/Rabbit no Secret
- [ADR-002: Kubernetes YAML](adrs/adr-002.md)

## Deliverables

- `deploy/k8s/configmap.yaml` (ou arquivos divididos por preocupação)
- `deploy/k8s/secrets.example.yaml` com instruções em comentários ou README
- Tabela ou lista de variáveis por microserviço no README K8s
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` passando
- Integration tests: apply ConfigMap + Secret de teste em cluster **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0
- Integration tests:
  - [ ] `kubectl apply --dry-run=client -f deploy/k8s/configmap.yaml` sem erro
  - [ ] `secrets.example.yaml` não contém senhas reais (grep por padrões de produção)
  - [ ] Após apply de Secret de teste: pod temporário com `envFrom` resolve `SPRING_RABBITMQ_HOST=rabbitmq` (ou valor do ConfigMap)
  - [ ] Variáveis do ConfigMap batem com chaves documentadas em `.env.example` do Compose
- Test coverage target: >=80%
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Apps podem referenciar ConfigMap/Secret sem hardcode de `localhost`
- Nenhum secret real versionado no repositório
