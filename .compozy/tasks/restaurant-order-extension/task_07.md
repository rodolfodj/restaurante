---
status: completed
title: Runbook cloud, limitações e ajustes operacionais
type: docs
complexity: medium
dependencies:
  - task_06
---

# Task 07: Runbook cloud, limitações e ajustes operacionais

## Overview

Publicar documentação operacional para deploy do piloto em Kubernetes: pré-requisitos de cluster/registry, sequência de `kubectl apply`, port-forward/Ingress, push de imagens e troubleshooting. Inclui documento de limitações do piloto e ajustes na coleção Postman para hosts cloud.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar `deploy/k8s/README.md` com pré-requisitos: `kubectl`, cluster ~4–8 Gi RAM, registry, namespace `restaurante-pilot`.
- MUST documentar ordem de apply: namespace → infra → secrets (manual) → configmap → apps.
- MUST documentar `kubectl port-forward` para order (8082), bar (8083), kitchen (8081) no smoke.
- MUST incluir seção **Limitações do piloto**: sem HA, stateful in-cluster, piloto ≠ produção, sem CI/CD (ADR-001).
- MUST documentar troubleshooting: `kubectl get pods`, `describe`, `logs`, RabbitMQ UI opcional (15672).
- SHOULD atualizar `Restaurante.postman_collection.json` com variável `baseUrl` ou hosts configuráveis.
- SHOULD adicionar link no `README.md` raiz para `deploy/docker/README.md` e `deploy/k8s/README.md`.
- MUST espelhar passos de smoke da task_03 adaptados para cloud.
</requirements>

## Subtasks

- [x] 07.1 Escrever pré-requisitos e provisionamento de Secret SMTP/DB
- [x] 07.2 Documentar build, tag, push e referência de imagem nos Deployments
- [x] 07.3 Documentar sequência de apply e verificação de readiness
- [x] 07.4 Escrever documento de limitações e critérios de não-objetivos do PRD
- [ ] 07.5 Atualizar Postman com variáveis de host/port-forward _(opcional/adiado)_
- [x] 07.6 Adicionar seção de teardown (`kubectl delete namespace`) e custo/ciclo de vida
- [x] 07.7 Revisar paridade de env com `deploy/docker/.env.example`

## Implementation Details

Ver TechSpec "Monitoramento e Observabilidade", "Considerações Técnicas" (riscos) e PRD funcionalidade 3 (repasse operacional). Referenciar ADR-002 para Ingress opcional comentado nos manifests. Smoke cloud usa mesmo payload e endpoints da task_03; diferença é apenas acesso HTTP via port-forward ou Ingress.

### Relevant Files

- `deploy/k8s/` — todos os manifests das tasks 04–06
- `deploy/docker/README.md` — runbook local para paridade de passos
- `Restaurante.postman_collection.json` — URLs hardcoded `localhost` hoje
- `README.md` (raiz) — fluxo de negócio e diagrama
- `.compozy/tasks/restaurant-order-extension/_prd.md` — métricas e não objetivos

### Dependent Files

- `.compozy/tasks/restaurant-order-extension/task_08.md` — executa checklist de sign-off usando este runbook

### Related ADRs

- [ADR-001: Piloto Rápido](adrs/adr-001.md) — limitações e escopo
- [ADR-002: Kubernetes YAML](adrs/adr-002.md) — port-forward padrão
- [ADR-003: Stateful in-cluster](adrs/adr-003.md) — riscos operacionais
- [ADR-004: Configuração Externalizada](adrs/adr-004.md) — secrets e workarounds

## Deliverables

- `deploy/k8s/README.md` completo
- Seção ou arquivo `LIMITATIONS.md` em `deploy/k8s/` (ou seção dedicada no README)
- `Restaurante.postman_collection.json` atualizado com variáveis de ambiente
- Link(s) no `README.md` raiz para runbooks deploy
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` passando
- Integration tests: revisão de runbook por checklist de completude **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0
- Integration tests:
  - [ ] Checklist: README lista todos os manifests em ordem de apply
  - [ ] Checklist: comandos port-forward cobrem POST `/order` e ambos PATCH
  - [ ] Checklist: limitações mencionam HA, multiambiente, features novas (PRD não objetivos)
  - [ ] Postman importa e resolve variável `baseUrl` para localhost e exemplo cloud
  - [ ] Outro revisor consegue seguir README sem passos omitidos (walkthrough ou peer review)
- Test coverage target: >=80% no código Java; documentação validada por checklist
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Runbook cloud publicado antes do sign-off (task_08)
- Limitações do piloto visíveis para evitar uso como produção definitiva
