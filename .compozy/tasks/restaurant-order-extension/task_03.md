---
status: completed
title: Runbook local WSL e validação smoke E2E
type: docs
complexity: medium
dependencies:
  - task_02
---

# Task 03: Runbook local WSL e validação smoke E2E

## Overview

Documentar o fluxo completo de desenvolvimento local no WSL (pré-requisitos, subida, smoke E2E, teardown) e registrar a execução bem-sucedida do cenário de aceite alinhado ao README e TechSpec. Este smoke local é pré-requisito para o sign-off cloud na task_08.

<critical>
- ALWAYS READ the PRD and TechSpec before starting
- REFERENCE TECHSPEC for implementation details — do not duplicate here
- FOCUS ON "WHAT" — describe what needs to be accomplished, not how
- MINIMIZE CODE — show code only to illustrate current structure or problem areas
- TESTS REQUIRED — every task MUST include tests in deliverables
</critical>

<requirements>
- MUST criar `deploy/docker/README.md` com pré-requisitos WSL2, Docker integrado, JDK 11, Maven 3 e clone no filesystem Linux (`~/...`).
- MUST documentar passos: `cp .env.example .env`, `docker compose up --build -d`, smoke, `docker compose down`.
- MUST incluir payload smoke JSON da TechSpec (kitchenItens e barItens não vazios; `statusBar`/`statusKitchen` = `PREPARING`).
- MUST documentar workarounds README vs código: `GET /order` (não `/orders`); notification sem REST — verificar Mongo/logs/e-mail.
- MUST documentar ordem flexível dos PATCH bar/kitchen e uso do `id` retornado no POST.
- SHOULD documentar MailHog opcional no Compose para SMTP sem egress.
- MUST registrar evidência de uma execução smoke local aprovada (data, executor, id do pedido) no README ou seção de sign-off.
</requirements>

## Subtasks

- [x] 03.1 Escrever seção de pré-requisitos e troubleshooting Docker no WSL
- [x] 03.2 Documentar comandos up/down e variáveis `.env`
- [x] 03.3 Documentar cenário smoke passo a passo (POST, PATCH bar, PATCH kitchen, verificação notification)
- [x] 03.4 Documentar lacunas README aceitas no piloto (listas vazias, rota GET)
- [x] 03.5 Executar smoke E2E local e registrar resultado aprovado com evidência
- [ ] 03.6 Opcional: adicionar serviço MailHog ao Compose e documentar uso

## Implementation Details

Ver TechSpec seções "Abordagem de Testes" (Smoke local), "Endpoints de API", "Modelos de Dados" (payload smoke) e "Lacunas README vs código". Endpoints: `POST http://localhost:8082/order`, `PATCH http://localhost:8083/bar-orders/{id}`, `PATCH http://localhost:8081/kitchen-orders/{id}`. Referenciar `Restaurante.postman_collection.json` para exemplos de request. Risco ADR-004: `BarMessage.orderId` é String e `StatusOrderMessage.orderId` é Long — documentar sintoma se listener falhar no smoke.

### Relevant Files

- `deploy/docker/docker-compose.yml` — stack alvo do runbook
- `deploy/docker/.env.example` — variáveis a copiar
- `README.md` (raiz) — regras de negócio de referência
- `Restaurante.postman_collection.json` — coleção smoke (localhost:8082/8083/8081)
- `order/src/main/java/com/br/restaurante/order/controller/OrderController.java` — `POST/GET /order`
- `bar/src/main/java/com/br/restaurante/bar/controller/BarController.java` — `PATCH /bar-orders/{id}`
- `kitchen/src/main/java/com/br/restaurante/kitchen/controller/KitchenController.java` — `PATCH /kitchen-orders/{id}`
- `notification/src/main/java/com/br/restaurante/notification/service/NotificationServiceImpl.java` — envio e-mail + persistência Mongo

### Dependent Files

- `deploy/k8s/README.md` — task_07 deve espelhar os mesmos passos de smoke com port-forward
- `.compozy/tasks/restaurant-order-extension/_prd.md` — critério de repetibilidade por segundo dev

### Related ADRs

- [ADR-005: Ambiente Local com Docker e WSL](adrs/adr-005.md)
- [ADR-004: Configuração Externalizada](adrs/adr-004.md) — workarounds de payload
- [ADR-001: Piloto Rápido](adrs/adr-001.md) — smoke como critério de sucesso

## Deliverables

- `deploy/docker/README.md` completo e revisável por outro desenvolvedor
- Registro de execução smoke local aprovada (seção Sign-off local)
- Unit tests com 80%+ coverage **(REQUIRED)** — `mvn test` inalterado e passando
- Integration tests: checklist smoke executado manualmente com critérios pass/fail **(REQUIRED)**

## Tests

- Unit tests:
  - [ ] `mvn test` na raiz retorna exit code 0 (sem regressão de código de app)
- Integration tests:
  - [ ] `POST /order` com payload TechSpec retorna HTTP 201/200 e corpo contém `id` utilizável
  - [ ] `PATCH /bar-orders/{id}` retorna sucesso e pedido bar em Mongo (`restaurante`)
  - [ ] `PATCH /kitchen-orders/{id}` retorna sucesso após ou antes do bar (ordem invertida)
  - [ ] Após ambos PATCH, fila `order-notification-queue` consumida: documento em Mongo notification ou log de e-mail SMTP/MailHog
  - [ ] `GET /order` em `localhost:8082` lista pedido com status bar/kitchen concluídos (cache Redis opcional)
  - [ ] Segundo desenvolvedor OU lacuna registrada conforme PRD (métrica repetibilidade)
- Test coverage target: >=80% no código Java existente; esta task valida checklist E2E documentado
- All tests must pass

## Success Criteria

- All tests passing
- Test coverage >=80%
- Runbook local permite repetir smoke em ≤ 1 dia útil (com acessos/Docker ok)
- Smoke local aprovado documentado antes de iniciar task_08
