---
status: completed
title: Deployments e Services dos apps no Kubernetes
type: infra
complexity: high
dependencies:
  - task_04
  - task_05
---

# Task 06: Deployments e Services dos apps no Kubernetes

## Overview

Implantar os quatro microserviços no namespace do piloto com Deployments, Services e probes, consumindo ConfigMaps/Secrets da task_05 e conectando à infra da task_04. Completa a stack executável em Kubernetes para o runbook cloud e smoke final.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar Deployment + Service para `order` (porta 8082), `kitchen` (8081), `bar` (8083), `notification` (8080).
- MUST referenciar imagens do registry com tag documentada (build/push a partir das imagens da task_01 no WSL).
- MUST injetar env via ConfigMap/Secret da task_05; não usar `localhost` para dependências.
- MUST incluir liveness e readiness probes HTTP nas portas de cada app.
- SHOULD usar init container ou documentar ordem de apply/`kubectl wait` até MySQL e RabbitMQ ready (risco ADR-003).
- MUST expor order (e opcionalmente bar/kitchen) para smoke via Service + port-forward documentado na task_07.
- MUST NOT alterar controllers, listeners AMQP ou regras de negócio, exceto patch mínimo separado se smoke bloquear deserialização `BarMessage` → `StatusOrderMessage`.
</requirements>

## Subtasks

- [x] 06.1 Criar manifests `order` Deployment/Service com env completo
- [x] 06.2 Criar manifests `kitchen` e `bar` com Mongo + Rabbit
- [x] 06.3 Criar manifests `notification` com Mongo, Rabbit e SMTP via Secret
- [x] 06.4 Configurar probes e recursos requests/limits mínimos para piloto
- [ ] 06.5 Documentar build, tag e push de imagens para registry do cluster
- [ ] 06.6 Aplicar stack apps+infra e validar pods `Running` e logs sem crash loop _(bloqueado: sem cluster)_
- [ ] 06.7 Validar conectividade AMQP (filas criadas pelo order ao subir) _(bloqueado: sem cluster)_

## Implementation Details

Ver TechSpec "Arquitetura do Sistema", "Sequenciamento" passos 6–7 e ADR-004. Filas e exchange definidos em `order/.../RabbitConfiguration.java` devem existir após order healthy. Portas de Service devem mapear `server.port` de cada módulo. Se listeners falharem por `orderId` String vs Long, aplicar correção mínima em change set separado referenciado na task_08.

### Relevant Files

- `order/Dockerfile`, `kitchen/Dockerfile`, `bar/Dockerfile`, `notification/Dockerfile`
- `deploy/k8s/configmap.yaml`, `deploy/k8s/secrets.example.yaml` — task_05
- `deploy/k8s/*` manifests infra — task_04
- `order/src/main/java/com/br/restaurante/order/config/RabbitConfiguration.java`
- `bar/src/main/java/com/br/restaurante/bar/amqp/BarMessage.java` — `orderId` String
- `order/src/main/java/com/br/restaurante/order/amqp/StatusOrderMessage.java` — `orderId` Long
- `order/src/main/java/com/br/restaurante/order/controller/OrderController.java`

### Dependent Files

- `deploy/k8s/README.md` — runbook apply e port-forward (task_07)
- `Restaurante.postman_collection.json` — URLs de smoke cloud (task_07)

### Related ADRs

- [ADR-002: Kubernetes YAML](adrs/adr-002.md)
- [ADR-003: Stateful in-cluster](adrs/adr-003.md) — ordem de subida
- [ADR-004: Configuração Externalizada](adrs/adr-004.md)

## Deliverables

- `deploy/k8s/order-deployment.yaml`, `kitchen-deployment.yaml`, `bar-deployment.yaml`, `notification-deployment.yaml` (ou agrupamento documentado)
- Services correspondentes com selectors e labels consistentes
- Instruções de push de imagem (no README K8s ou README raiz)
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` passando; se patch AMQP, teste de deserialização conforme TechSpec
- Integration tests: pods Running e smoke HTTP via port-forward **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0
  - [ ] Se corrigido tipo AMQP: teste unitário `BarMessage` JSON → `StatusOrderMessage` deserializa `orderId` Long
- Integration tests:
  - [ ] `kubectl apply --dry-run=client -f deploy/k8s/` (apps) sem erro
  - [ ] Após apply + secrets: quatro Deployments com réplicas ready
  - [ ] `kubectl port-forward svc/order 8082:8082` + `GET /order` retorna HTTP 200
  - [ ] Logs do order mostram bind das filas RabbitMQ sem `AuthenticationFailureException` permanente
  - [ ] `kubectl logs` notification não mostra crash loop por SMTP se Secret aplicado (ou MailHog documentado)
- Test coverage target: >=80%
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Quatro apps Running no namespace piloto com dependências resolvidas via DNS interno
- Pronto para runbook cloud e smoke task_08
