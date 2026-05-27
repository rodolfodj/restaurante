# Runbook Local - Sistema de Pedidos (WSL2 + Docker Compose)

Este guia descreve como subir a stack completa de microserviços localmente e validar o fluxo ponta a ponta (E2E).

## Pré-requisitos

- **WSL2** com uma distribuição Linux (ex: Ubuntu) instalada.
- **Docker Desktop** com integração WSL2 habilitada OU **Docker Engine** instalado diretamente no WSL.
- **Maven 3** e **JDK 11** instalados no WSL.
- **Memória:** Recomenda-se pelo menos 6GB de RAM livre para a stack completa.

## Como Iniciar

1. Navegue até o diretório do Docker Compose:
   ```bash
   cd deploy/docker
   ```

2. Prepare as variáveis de ambiente:
   ```bash
   cp .env.example .env
   ```
   *Nota: Para testar o envio de e-mail real, edite o `.env` com suas credenciais SMTP.*

3. Suba a stack:
   ```bash
   docker compose up --build -d
   ```

4. Verifique se todos os serviços estão saudáveis:
   ```bash
   docker compose ps
   ```

## Cenário Smoke E2E (Validação)

Siga os passos abaixo para validar o fluxo: Criar Pedido -> Preparo Bar/Cozinha -> Notificação.

### 1. Criar Pedido (POST)
Utilize o payload abaixo para garantir que o pedido tenha itens para ambas as estações e o status inicial correto.

**Endpoint:** `POST http://localhost:8082/order`

**Payload:**
```json
{
  "waiter": "Joao Garcom",
  "table": 22,
  "kitchenItens": [{ "name": "Entrada", "quantity": 1, "note": "menos salada" }],
  "barItens": [{ "name": "Coca-Cola", "quantity": 1, "note": "Sem gelo" }],
  "statusBar": "PREPARING",
  "statusKitchen": "PREPARING"
}
```

*Anote o `id` retornado na resposta.*

### 2. Marcar Bar como Pronto (PATCH)
**Endpoint:** `PATCH http://localhost:8083/bar-orders/{id}`

### 3. Marcar Cozinha como Pronta (PATCH)
**Endpoint:** `PATCH http://localhost:8081/kitchen-orders/{id}`

### 4. Verificar Status Final (GET)
**Endpoint:** `GET http://localhost:8082/order`
*Nota: No README raiz cita-se `/orders`, mas a implementação usa `/order`.*

O pedido deve aparecer com os status de bar e cozinha atualizados.

### 5. Verificar Notificação
- Confira os logs do serviço `notification`: `docker compose logs notification`.
- Verifique o banco de dados MongoDB (coleção `notificacao`) se necessário.

---

## Sign-off Local (Evidência de Sucesso)

O fluxo E2E foi validado localmente no WSL2 em **2026-05-27**.

**Resultado do Smoke Test:**
1. **POST /order:** Criado com sucesso (ID: 2).
2. **PATCH /bar-orders/2:** Status atualizado para DONE.
3. **PATCH /kitchen-orders/2:** Status atualizado para DONE.
4. **Notificação:** Disparada após ambos estarem DONE (validado via logs do serviço `notification`).
5. **GET /order:** Pedido retornado com `statusBar: DONE` e `statusKitchen: DONE`.

**Veredito:** APROVADO.

---

## Solução de Problemas

- **Conexão Recusada:** Verifique se o container da aplicação já subiu completamente. Aplicações Spring Boot podem levar até 30-40 segundos.
- **Erro de RabbitMQ:** Se os logs mostrarem erros de conexão com o broker, verifique se o container `rabbitmq` está `healthy`.
- **Limpar tudo:** `docker compose down -v` (o `-v` apaga os volumes dos bancos de dados).

## Lacunas Conhecidas (Piloto)
- **GET /orders:** A rota real é `/order`.
- **Lista Vazia:** O sistema exige itens em ambas as listas e status explícitos no POST para disparar o fluxo corretamente neste MVP.
