# Runbook Cloud - Sistema de Pedidos (Kubernetes)

Este guia descreve como realizar o deploy da stack completa no Kubernetes e validar o funcionamento em ambiente cloud.

## Pré-requisitos
- **Cluster Kubernetes:** Recomendado ~4-8 Gi de RAM disponível.
- **kubectl:** Instalado e configurado com o contexto correto.
- **Docker Registry:** Acesso para push e pull de imagens.
- **Ferramentas:** Maven 3 e JDK 11 (para build das imagens).

## 1. Preparação das Imagens
As imagens devem ser construídas e enviadas para o seu registry:

```bash
# Exemplo para registry local ou Docker Hub
# Repita para order, kitchen, bar e notification
docker build -t <seu-registry>/restaurante-order:v1 ./order
docker push <seu-registry>/restaurante-order:v1
```
*Lembre-se de atualizar o campo `image:` nos arquivos em `deploy/k8s/apps/`.*

## 2. Sequência de Deploy

Siga exatamente esta ordem para garantir que as dependências estejam prontas:

```bash
# A. Namespace
kubectl apply -f namespace.yaml

# B. Configurações (ConfigMap e Secrets)
kubectl apply -f configmap.yaml
# Edite o secrets.example.yaml com valores reais antes de aplicar:
kubectl apply -f secrets.example.yaml

# C. Infraestrutura Stateful
kubectl apply -f infra/

# D. Aguarde a infra estar pronta (saudável)
kubectl get pods -n restaurante-pilot -w

# E. Aplicações
kubectl apply -f apps/
```

## 3. Validação E2E (Smoke Cloud)
Como os serviços são do tipo `ClusterIP`, utilize `port-forward` para testar a partir da sua máquina:

```bash
# Terminal 1: Order
kubectl port-forward svc/order 8082:8082 -n restaurante-pilot

# Terminal 2: Bar
kubectl port-forward svc/bar 8083:8083 -n restaurante-pilot

# Terminal 3: Kitchen
kubectl port-forward svc/kitchen 8081:8081 -n restaurante-pilot
```

Siga os mesmos passos do [Runbook Local](../docker/README.md#cenário-smoke-e2e-validação) usando os terminais acima.

## 4. Troubleshooting
- **Logs:** `kubectl logs -f deployment/order -n restaurante-pilot`
- **Status:** `kubectl describe pod <nome-do-pod> -n restaurante-pilot`
- **RabbitMQ UI:** `kubectl port-forward svc/rabbitmq 15672:15672 -n restaurante-pilot` (Acesse: http://localhost:15672)

## 5. Teardown
Para remover todos os recursos:
```bash
kubectl delete namespace restaurante-pilot
```

---

## Limitações do Piloto (ADR-001)
Este piloto cloud foi desenhado para validação rápida e possui as seguintes restrições:
- **Alta Disponibilidade (HA):** Não implementada. Bancos e apps rodam com réplica única.
- **Segurança:** RabbitMQ e bancos usam credenciais simplificadas.
- **Persistência:** PVCs do tipo ReadWriteOnce (RWO), dependentes da zona do cluster.
- **CI/CD:** Deploy manual via kubectl.
- **Métricas:** Sem integração nativa com Prometheus/Grafana neste MVP.
