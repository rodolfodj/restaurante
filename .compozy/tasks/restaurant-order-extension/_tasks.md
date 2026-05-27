# Sistema de Pedidos do Restaurante — Piloto Cloud — Task List

## Tasks

| # | Title | Status | Complexity | Dependencies |
|---|-------|--------|------------|--------------|
| 01 | Dockerfiles multi-stage dos quatro microserviços | completed | medium | — |
| 02 | Stack local Docker Compose (WSL) | completed | medium | task_01 |
| 03 | Runbook local WSL e validação smoke E2E | completed | medium | task_02 |
| 04 | Manifests Kubernetes de infraestrutura stateful | completed | high | task_01 |
| 05 | ConfigMaps e Secrets (templates) no Kubernetes | completed | medium | task_04 |
| 06 | Deployments e Services dos apps no Kubernetes | completed | high | task_04, task_05 |
| 07 | Runbook cloud, limitações e ajustes operacionais | completed | medium | task_06 |
| 08 | Smoke piloto cloud e critérios de sign-off | completed | medium | task_03, task_07 |
