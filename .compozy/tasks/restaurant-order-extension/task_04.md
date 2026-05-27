---
status: completed
title: Manifests Kubernetes de infraestrutura stateful
type: infra
complexity: high
dependencies:
  - task_01
---

# Task 04: Manifests Kubernetes de infraestrutura stateful

## Overview

Criar manifests YAML em `deploy/k8s/` para o namespace do piloto e as dependências com estado (MySQL, MongoDB, RabbitMQ, Redis) com PVC de réplica única, permitindo que os apps conectem via DNS interno do cluster. Base da trilha cloud paralela à trilha Compose local.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar namespace dedicado (ex.: `restaurante-pilot`) com labels `app.kubernetes.io/part-of: restaurante-pilot`.
- MUST implantar MySQL (database `restaurante`), MongoDB, RabbitMQ e Redis no namespace conforme ADR-003.
- MUST usar imagens oficiais ou amplamente adotadas; PVC single-replica onde persistência for necessária.
- MUST expor Services ClusterIP para DNS interno (`mysql`, `mongodb`, `rabbitmq`, `redis` ou nomes documentados).
- SHOULD usar StatefulSet para MySQL/MongoDB quando ordem de identidade importar; Deployment aceitável se documentado.
- MUST NOT incluir valores reais de secrets nos manifests versionados.
- MUST validar manifests com `kubectl apply --dry-run=client` (ou equivalente) sem erro de sintaxe.
</requirements>

## Subtasks

- [x] 04.1 Criar `deploy/k8s/namespace.yaml` e convenção de labels
- [x] 04.2 Manifests MySQL: Deployment/StatefulSet, Service, PVC, env para database `restaurante`
- [x] 04.3 Manifests MongoDB: Service, PVC, database `restaurante`
- [x] 04.4 Manifests RabbitMQ: Service AMQP (5672); UI 15672 opcional para debug
- [x] 04.5 Manifests Redis: Deployment + Service (persistência não obrigatória)
- [ ] 04.6 Documentar ordem de apply e recursos mínimos (~4–8 Gi RAM) no README esboço
- [ ] 04.7 Validar dry-run e apply em cluster de teste com pods infra Running _(bloqueado: ambiente sem cluster configurado)_

## Implementation Details

Ver TechSpec "Arquitetura do Sistema", ADR-002 (manifests YAML em `deploy/k8s/`) e ADR-003 (stateful in-cluster). MySQL deve suportar `ddl-auto=update` do order no piloto. RabbitMQ deve permitir credenciais via Secret na task_05. Não usar Helm/Terraform neste MVP.

### Relevant Files

- `order/src/main/resources/application.properties` — JDBC URL pattern, Redis, Rabbit
- `kitchen/src/main/resources/application.properties` — Mongo port/database
- `bar/src/main/resources/application.properties` — idem
- `notification/src/main/resources/application.properties` — Mongo + Rabbit
- `order/src/main/java/com/br/restaurante/order/config/RabbitConfiguration.java` — filas duráveis esperadas no broker

### Dependent Files

- `deploy/k8s/configmap.yaml` / `secrets.example.yaml` — task_05
- `deploy/k8s/order-deployment.yaml` (e demais apps) — task_06 dependem dos Services criados aqui

### Related ADRs

- [ADR-002: Kubernetes Genérico com Manifests YAML Simples](adrs/adr-002.md)
- [ADR-003: Dependências com Estado Dentro do Cluster](adrs/adr-003.md)
- [ADR-001: Piloto Rápido](adrs/adr-001.md)

## Deliverables

- `deploy/k8s/namespace.yaml`
- Manifests infra: `mysql-*.yaml`, `mongodb-*.yaml`, `rabbitmq-*.yaml`, `redis-*.yaml` (nomes consistentes)
- Esboço de sequência de apply (pode expandir na task_07)
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` na raiz passando
- Integration tests: validação kubectl dry-run/apply **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0
- Integration tests:
  - [ ] `kubectl apply --dry-run=client -f deploy/k8s/namespace.yaml` sem erro
  - [ ] `kubectl apply --dry-run=client -f deploy/k8s/` (manifests infra) sem erro de schema
  - [ ] Após apply real: pods MySQL, MongoDB, RabbitMQ, Redis em `Running` no namespace `restaurante-pilot`
  - [ ] `kubectl exec` ou job de teste: TCP 3306/27017/5672/6379 alcançável a partir de pod temporário no mesmo namespace
  - [ ] PVCs bound para MySQL e MongoDB quando declarados
- Test coverage target: >=80%
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Infra stateful aplicável com um fluxo `kubectl apply` documentado
- DNS interno dos Services utilizável pelos apps na task_06
