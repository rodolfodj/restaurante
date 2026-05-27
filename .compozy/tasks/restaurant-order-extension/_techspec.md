# TechSpec: Piloto de Pedidos do Restaurante em Cloud

## Resumo Executivo

Esta especificação traduz o PRD *Sistema de Pedidos do Restaurante — Piloto de Produção em Cloud* em um plano de implementação **somente de infraestrutura e operação**: containerizar os quatro microserviços Spring Boot existentes (`order`, `kitchen`, `bar`, `notification`), subir dependências (MySQL, MongoDB, RabbitMQ, Redis) no mesmo namespace Kubernetes e validar o fluxo E2E documentado no README raiz, **sem novas capacidades de negócio**.

A abordagem segue o [ADR-001](adrs/adr-001.md) (piloto rápido): manifests YAML simples em `deploy/k8s/`, stateful no cluster ([ADR-003](adrs/adr-003.md)) e configuração por variáveis de ambiente/Secrets ([ADR-004](adrs/adr-004.md)), em Kubernetes genérico ([ADR-002](adrs/adr-002.md)).

**Ambiente local (obrigatório):** a stack completa roda com **Docker Compose dentro do WSL2** ([ADR-005](adrs/adr-005.md)) — `deploy/docker/docker-compose.yml`, comandos `docker`/`docker compose` executados no terminal da distro Linux, repositório preferencialmente no filesystem WSL (`~/...`).

**Trade-off principal:** velocidade e aprendizado do time em cloud em detrimento de repetibilidade empacotada (Helm), HA e serviços gerenciados — dívida aceita e documentada no runbook de limitações. Localmente, Compose prioriza feedback rápido; na cloud, Kubernetes valida o piloto.

**Premissas:** cluster Kubernetes acessível ao time para sign-off cloud; desenvolvimento e smoke local em **WSL2 + Docker**; validação E2E manual via Postman/curl a partir do Windows (apontando para `localhost` publicado pelo Compose no WSL); e-mail via SMTP de teste ou MailHog.

## Arquitetura do Sistema

### Visão dos Componentes

| Componente | Responsabilidade | Porta (app) | Persistência |
|------------|------------------|-------------|--------------|
| **order** | API de pedidos; orquestra status; publica/consuma filas | 8082 | MySQL + Redis (cache) |
| **kitchen** | Consumo `order-kitchen-queue`; PATCH conclusão cozinha | 8081 | MongoDB |
| **bar** | Consumo `order-bar-queue`; PATCH conclusão bar | 8083 | MongoDB |
| **notification** | Consumo `order-notification-queue`; e-mail + Mongo | 8080 | MongoDB |
| **rabbitmq** | Exchange topic `order-exchange`, filas duráveis | 5672 | Volume opcional |
| **mysql** | Schema `restaurante` para entidade `Order` | 3306 | PVC single-replica |
| **mongodb** | Coleções kitchen/bar/notification | 27017 | PVC single-replica |
| **redis** | Cache `GET /order` | 6379 | Sem persistência obrigatória |

### Fluxo de Dados (inalterado em relação ao código atual)

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant Order as order
    participant Bar as bar
    participant Kitchen as kitchen
    participant RMQ as RabbitMQ
    participant Notif as notification

    Dev->>Order: POST /order
    Order->>Order: persist MySQL
    Order->>RMQ: order-bar / order-kitchen
    RMQ->>Bar: order-bar-queue
    RMQ->>Kitchen: order-kitchen-queue
    Dev->>Bar: PATCH /bar-orders/{id}
    Bar->>RMQ: bar-order
    RMQ->>Order: bar-order-queue
    Dev->>Kitchen: PATCH /kitchen-orders/{id}
    Kitchen->>RMQ: kitchen-order
    RMQ->>Order: kitchen-order-queue
    Order->>RMQ: order-notification
    RMQ->>Notif: order-notification-queue
    Notif->>Notif: e-mail + Mongo
```

### Interações Externas

- **SMTP:** Gmail ou servidor de teste; credenciais em `.env` local (Compose) ou Secret (K8s). Opcional: **MailHog** no Compose para desenvolvimento sem egress.
- **Cliente HTTP (cloud):** `kubectl port-forward` ou Ingress até os Services.
- **Cliente HTTP (local):** Postman/curl no Windows ou WSL para `localhost:8082` (order), `8083` (bar), `8081` (kitchen) — portas mapeadas pelo Compose no WSL.

## Ambiente Local (Docker + WSL)

### Requisitos

| Item | Detalhe |
|------|---------|
| SO host | Windows 10/11 com **WSL2** habilitado |
| Distro | Ubuntu (ou equivalente) como ambiente padrão do time |
| Docker | Docker Desktop com **WSL integration** na distro **ou** `docker-ce` + `docker compose` plugin instalados no WSL |
| JDK/Maven | JDK 11 + Maven 3 no WSL (build das imagens e desenvolvimento) |
| Código | Clone em path Linux do WSL (ex. `~/dev/restaurante`), evitando `/mnt/c/` para build e volumes |

### Estrutura de entrega local

```
deploy/docker/
├── docker-compose.yml    # infra + 4 apps
├── .env.example          # hosts, senhas, SMTP (sem secrets reais)
└── README.md             # runbook WSL: pré-requisitos, up/down, smoke
```

### Comportamento do Compose

- Serviços de infraestrutura: `mysql`, `mongodb`, `rabbitmq`, `redis` (nomes de host = nome do service, ex. `mysql`, `rabbitmq`).
- Apps: `order`, `kitchen`, `bar`, `notification` — `build` apontando para Dockerfiles em cada módulo; `environment` espelhando variáveis Spring do ADR-004.
- Rede bridge única; dependências com `depends_on` e **healthchecks** em MySQL, MongoDB e RabbitMQ antes dos apps.
- Portas publicadas no host WSL (acessíveis como `localhost` no Windows): 8082, 8081, 8083, 8080.

### Fluxo do desenvolvedor (local)

1. Abrir terminal **WSL** na raiz do repositório (filesystem Linux).
2. `cd deploy/docker && cp .env.example .env` e ajustar SMTP de teste.
3. `docker compose up --build -d`
4. Executar smoke E2E (mesmo payload e passos do piloto cloud).
5. `docker compose down` ao encerrar.

### Paridade local ↔ cloud

| Aspecto | Local (WSL + Compose) | Cloud (K8s) |
|---------|----------------------|-------------|
| Orquestração | Docker Compose | Manifests YAML |
| DNS entre serviços | Nome do service Compose | `*.svc.cluster.local` |
| Config | `.env` + `environment` | ConfigMap + Secret |
| Imagens | `docker compose build` | build + push registry |
| Smoke | `localhost:porta` | port-forward / Ingress |

As **mesmas imagens** (Dockerfiles dos quatro módulos) alimentam local e cloud; evitar configuração só em um dos dois runbooks.

## Design de Implementação

### Interfaces Centrais

O piloto **não introduz** novas interfaces de domínio. O contrato de atualização de status permanece no serviço existente:

```java
public interface KitchenService {
    void receiveOrder(OrderMessage message);
    void orderDone(String orderId);
}
```

(`BarService` espelha a mesma forma.) Listeners AMQP e controllers REST continuam como ponto de entrada; a TechSpec restringe mudanças a empacotamento e configuração.

### Modelos de Dados

Sem alteração de schema para o MVP.

| Entidade | Serviço | Armazenamento | Campos relevantes ao smoke |
|----------|---------|---------------|----------------------------|
| `Order` | order | MySQL (`orders`) | `id`, `waiter`, `tableNo`, `statusBar`, `statusKitchen`, itens |
| `KitchenOrder` | kitchen | MongoDB | `_id` = id do pedido (String), `status` |
| `BarOrder` | bar | MongoDB | idem |
| `Notification` | notification | MongoDB | `orderId`, `tableNo`, `waiter` |

**Payload smoke (POST `/order`)** — alinhado ao README, com workarounds documentados:

```json
{
  "waiter": "João Garçom",
  "table": 22,
  "kitchenItens": [{ "name": "Entrada", "quantity": 1, "note": "menos salada" }],
  "barItens": [{ "name": "Coca-Cola", "quantity": 1, "note": "Sem gelo" }],
  "statusBar": "PREPARING",
  "statusKitchen": "PREPARING"
}
```

Não enviar listas vazias; não omitir `statusBar`/`statusKitchen` (campos `@NotNull` em `Order`).

### Endpoints de API

| Método | Caminho | Serviço | Uso no piloto |
|--------|---------|---------|---------------|
| POST | `/order` | order | Criar pedido |
| GET | `/order` | order | Listar (opcional; cache Redis) |
| PATCH | `/bar-orders/{id}` | bar | Marcar bar pronto |
| PATCH | `/kitchen-orders/{id}` | kitchen | Marcar cozinha pronta |

**Nota:** README cita `GET /orders`; implementação expõe `GET /order` — runbook usa o caminho real.

Filas RabbitMQ (definidas em `order`…`RabbitConfiguration`): `order-bar-queue`, `order-kitchen-queue`, `bar-order-queue`, `kitchen-order-queue`, `order-notification-queue`; exchange `order-exchange` (topic).

## Pontos de Integração

| Sistema | Finalidade | Autenticação | Erro / retry |
|---------|------------|--------------|--------------|
| RabbitMQ | Mensageria entre MS | user/senha em Secret | Apps reiniciam; filas duráveis; runbook: checar pods RMQ |
| MySQL | Pedidos centralizados | root/senha em Secret | `ddl-auto=update` no piloto; aguardar readiness |
| MongoDB | Pedidos por estação + notificações | sem auth no piloto (rede interna) | Aguardar readiness |
| Redis | Cache listagem | sem auth no piloto | Falha degrada para DB se cache off |
| SMTP | E-mail de notificação | `SPRING_MAIL_USERNAME/PASSWORD` em Secret | Log TRACE em notification; falha visível no pod |

## Análise de Impacto

| Componente | Tipo de impacto | Descrição e risco | Ação necessária |
|------------|-----------------|-------------------|-----------------|
| `order/`, `kitchen/`, `bar/`, `notification/` | Modificado (build) | Dockerfiles + possível `.dockerignore` | Criar imagens; CI local `docker build` |
| `application.properties` (todos) | Não commitar secrets | Risco de vazamento se imagem embutir senha | Override 100% via env no K8s |
| `deploy/docker/` | Novo | Compose + `.env.example` + README WSL | Runbook local obrigatório |
| `deploy/k8s/` | Novo | Manifests + README runbook cloud | Criar após validar imagens no Compose |
| `README.md` (raiz) | Referência | Regras de negócio para aceite | Runbook referencia; não reescrever no MVP |
| `Restaurante.postman_collection.json` | Referência | Smoke manual | Atualizar URLs base se variável de host |
| Testes `*ApplicationTests` | Sem mudança | Apenas `contextLoads` | Opcional: job CI build Maven |

## Abordagem de Testes

### Testes Unitários

- **Escopo MVP:** manter testes existentes (`contextLoads`); **não** exigir novos unitários para sign-off do piloto.
- Se correção mínima de serialização AMQP for necessária, adicionar teste de deserialização `BarMessage` → `StatusOrderMessage` apenas nesse change set.

### Testes de Integração / E2E

| Cenário | Passos | Critério de sucesso |
|---------|--------|---------------------|
| Smoke local (WSL) | 1) `docker compose up` 2–5) idem cloud | Mesmos critérios; executar **antes** do sign-off cloud |
| Smoke piloto cloud | 1) Deploy K8s 2–5) idem | Idem |
| Repetibilidade | Segundo dev segue runbook (WSL + cloud) | Mesmo resultado ou lacuna registrada no PRD |

**Dependências local:** WSL2, Docker integrado, `.env` preenchido, portas 8080–8083 livres.

**Dependências cloud:** namespace `restaurante-pilot`, Secrets aplicados, port-forward ativo nos três serviços HTTP usados no fluxo.

**Dados de teste:** payload acima; `id` retornado no POST usado nos PATCH.

## Sequenciamento de Desenvolvimento

### Ordem de Construção

1. **Dockerfiles (4 módulos)** — sem dependências; validar `mvn package` + `docker build` no **WSL**.
2. **`deploy/docker/docker-compose.yml` + `.env.example` + README WSL** — depende do passo 1; smoke E2E local.
3. **Runbook local e smoke aprovado no WSL** — depende do passo 2.
4. **Manifests K8s de infraestrutura** — depende do passo 1 (mesmas imagens base de infra).
5. **ConfigMaps e Secrets (templates)** — depende do passo 4.
6. **Manifests K8s dos apps** — depende dos passos 4 e 5; reutilizar tags de imagem validadas no passo 3.
7. **Runbook cloud + limitações** — depende dos passos 4–6.
8. **Smoke cloud e sign-off do piloto** — depende do passo 7.

### Dependências Técnicas

**Local (WSL):**

- Windows com WSL2; distro Linux configurada.
- Docker Engine acessível **dentro do WSL** (Docker Desktop WSL integration ou `docker-ce`).
- Maven 3 + JDK 11 no WSL; ~4–6 Gi RAM para Compose com stack completa.

**Cloud:**

- Cluster Kubernetes com ~4–8 Gi RAM livres para o piloto.
- `kubectl`; registry acessível pelo cluster; push documentado após build no WSL.
- Secret SMTP ou MailHog conforme egress do cluster.

## Monitoramento e Observabilidade

Escopo mínimo conforme PRD:

| Sinal | Onde | Uso no piloto |
|-------|------|---------------|
| Logs TRACE Spring Web | stdout dos pods | Depurar 4xx/5xx e handlers |
| Logs AMQP / JPA | order, bar, kitchen | Confirmar publish/consume |
| `kubectl get pods`, `describe`, `logs` | cluster | Runbook de troubleshooting |
| RabbitMQ Management UI | opcional (port-forward 15672) | Ver filas e mensagens presas |

**Fora do escopo:** APM, tracing distribuído, alertas, métricas Prometheus.

## Considerações Técnicas

### Decisões Principais

| Decisão | Racional | Trade-off | Alternativas rejeitadas |
|---------|----------|-----------|-------------------------|
| Piloto rápido (ADR-001) | E2E em cloud o mais cedo possível | Deploy ad hoc | Helm/Terraform neste MVP |
| Docker Compose + WSL (ADR-005) | Smoke local rápido no time Windows | Dois runbooks (local/cloud) | Só JAR nativo no WSL |
| K8s + YAML (ADR-002) | Piloto cloud | Menos parametrização | Compose como deploy cloud |
| Stateful in-cluster (ADR-003) | Stack autocontida | Sem HA/backup | DB gerenciado cloud |
| Só env vars (ADR-004) | Zero feature nova | Runbook com workarounds | Corrigir todos os gaps README antes |

### Riscos Conhecidos

| Risco | Probabilidade | Mitigação |
|-------|---------------|-----------|
| `orderId` String vs Long nas filas bar/kitchen → order | Média | Validar no smoke; patch mínimo se listener falhar |
| Apps sobem antes do MySQL/RMQ | Alta | Init container ou `kubectl wait`; reaplicar deployments |
| Egress SMTP bloqueado | Média | MailHog no cluster ou caixa de teste interna |
| Piloto tratado como produção | Média | Documento de limitações + label “pilot” no namespace |
| Credencial em git history | Baixa se corrigido | Rotacionar; Secret apenas no cluster |
| Docker não visível no WSL | Média | Verificar WSL integration; reiniciar Docker Desktop |
| Performance ruim em `/mnt/c/` | Alta | Clonar repo no filesystem Linux do WSL |

### Lacunas README vs código (dívida aceita no piloto)

| Item README | Comportamento atual | Ação MVP |
|-------------|---------------------|----------|
| `GET /orders` | `GET /order` | Documentar no runbook |
| Lista vazia → DONE sem fila | Sempre publica bar e kitchen | Smoke com ambas listas preenchidas |
| Notification “resposta em texto” | Sem REST; só e-mail + Mongo | Verificar Mongo/logs no passo 5 |

## Registros de Decisão de Arquitetura

- [ADR-001: Piloto Rápido para Produção em Cloud](adrs/adr-001.md) — Piloto com automação mínima; E2E em cloud antes de empacotamento reproduzível.
- [ADR-002: Kubernetes Genérico com Manifests YAML Simples](adrs/adr-002.md) — Deploy via `deploy/k8s/` sem Helm neste MVP.
- [ADR-003: Dependências com Estado Dentro do Cluster no Piloto](adrs/adr-003.md) — MySQL, MongoDB, RabbitMQ e Redis no namespace do piloto.
- [ADR-004: Configuração Externalizada Sem Alterar Regras de Negócio](adrs/adr-004.md) — Env/Secrets + Dockerfiles; workarounds de payload; sem novas APIs.
- [ADR-005: Ambiente Local com Docker e WSL](adrs/adr-005.md) — Compose em `deploy/docker/`, execução exclusiva no WSL2; K8s permanece alvo do piloto cloud.
