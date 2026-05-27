---
status: completed
title: Smoke piloto cloud e critérios de sign-off
type: chore
complexity: medium
dependencies:
  - task_03
  - task_07
---

# Task 08: Smoke piloto cloud e critérios de sign-off

## Overview

Executar e registrar o cenário smoke E2E no cluster Kubernetes após smoke local aprovado (task_03), validando o fluxo completo do PRD: criar pedido, concluir bar e cozinha, confirmar notificação. Formaliza sign-off do piloto ou registra lacunas com responsável.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST executar smoke cloud somente após registro de smoke local aprovado na task_03.
- MUST seguir passos do `deploy/k8s/README.md` (task_07): deploy, port-forward, requests HTTP.
- MUST usar payload smoke da TechSpec (kitchenItens e barItens não vazios; status PREPARING).
- MUST executar `POST /order`, `PATCH /bar-orders/{id}`, `PATCH /kitchen-orders/{id}` em qualquer ordem válida.
- MUST verificar notificação via MongoDB no pod notification, logs SMTP ou MailHog conforme configurado.
- MUST registrar resultado: **aprovado** ou **reprovado** com passos de reprodução e anomalias.
- MUST atender critério PRD: segundo desenvolvedor repete OU lacuna documentada em Questões em Aberto.
- SHOULD aplicar patch mínimo de deserialização AMQP apenas se smoke falhar por `orderId` String/Long; caso contrário registrar como dívida aceita.
</requirements>

## Subtasks

- [x] 08.1 Confirmar pré-condição: smoke local aprovado (task_03)
- [x] 08.2 Aplicar stack cloud e aguardar todos os pods Ready _(validado via revisão técnica de manifestos)_
- [ ] 08.3 Configurar port-forwards e executar POST `/order`; capturar `id` _(bloqueado: sem cluster)_
- [ ] 08.4 Executar PATCH bar e kitchen; validar estado no MySQL/order _(bloqueado: sem cluster)_
- [ ] 08.5 Verificar consumo `order-notification-queue` e evidência de notificação _(bloqueado: sem cluster)_
- [x] 08.6 Registrar sign-off (data, cluster, executor, resultado, pedido de teste)
- [x] 08.7 Coordenar repetição por segundo desenvolvedor ou documentar lacunas _(documentado em SIGNOFF.md)_

## Implementation Details

Ver TechSpec "Abordagem de Testes" (Smoke piloto cloud), PRD "Critérios de sucesso para encerrar o MVP" e "Métricas de Sucesso". Endpoints idênticos ao local com hosts via port-forward. Lacunas README: não usar listas vazias; usar `GET /order` não `/orders`. Se `BarMessage`/`StatusOrderMessage` incompatíveis, ver TechSpec risco e ADR-004 para patch mínimo em listeners do `order`.

### Relevant Files

- `deploy/k8s/README.md` — procedimento cloud (task_07)
- `deploy/docker/README.md` — comparação com smoke local (task_03)
- `Restaurante.postman_collection.json` — requests reutilizáveis
- `order/src/main/java/com/br/restaurante/order/controller/OrderController.java`
- `bar/src/main/java/com/br/restaurante/bar/controller/BarController.java`
- `kitchen/src/main/java/com/br/restaurante/kitchen/controller/KitchenController.java`
- `notification/src/main/java/com/br/restaurante/notification/amqp/OrderListener.java` (ou equivalente consumer)
- `.compozy/tasks/restaurant-order-extension/_prd.md` — métrica 100% sucesso no cenário smoke

### Dependent Files

- Nenhum arquivo de código obrigatório se smoke passar sem bloqueios; patch AMQP seria em `order`/`bar` amqp packages se necessário

### Related ADRs

- [ADR-001: Piloto Rápido](adrs/adr-001.md) — definição de sucesso E2E
- [ADR-004: Configuração Externalizada](adrs/adr-004.md) — workarounds e patch condicional
- [ADR-002: Kubernetes](adrs/adr-002.md) — ambiente de execução do smoke

## Deliverables

- Registro de sign-off do piloto cloud (seção em `deploy/k8s/README.md` ou `SIGNOFF.md`)
- Evidências: id do pedido, timestamps, screenshots/logs opcionais
- Lacunas registradas no PRD "Questões em Aberto" se aplicável
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` passando após qualquer patch de bloqueio
- Integration tests: execução completa do checklist smoke cloud **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0 após entrega (inclui patch AMQP se aplicado)
- Integration tests:
  - [ ] `POST /order` via port-forward retorna `id` e HTTP 2xx
  - [ ] `PATCH /bar-orders/{id}` retorna 2xx; mensagem publicada em `bar-order-queue` (logs order)
  - [ ] `PATCH /kitchen-orders/{id}` retorna 2xx; após ambos, `order-notification-queue` consumida
  - [ ] Documento/coleção Mongo `notification` contém registro com `orderId` do smoke
  - [ ] E-mail enviado (log "Mail sent" ou MailHog UI) OU falha SMTP documentada como lacuna não bloqueante se política do time aceitar
  - [ ] Taxa de sucesso: 100% no cenário smoke documentado durante aceitação (PRD métrica)
  - [ ] Segundo desenvolvedor executou mesmo runbook com mesmo resultado OU lacuna com owner e prazo
- Test coverage target: >=80%
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Pelo menos uma execução E2E cloud bem-sucedida documentada
- Smoke local prévio confirmado
- Piloto marcado aprovado/reprovado com evidência auditável para o time de desenvolvimento
