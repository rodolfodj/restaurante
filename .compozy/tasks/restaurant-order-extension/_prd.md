# PRD: Sistema de Pedidos do Restaurante — Piloto de Produção em Cloud

## Visão Geral

A plataforma de pedidos do restaurante coordena pedidos no salão entre os serviços de pedido (order), cozinha (kitchen), bar e notificação. Hoje o sistema é construído e testado principalmente como stack local de microserviços. O time de desenvolvimento precisa comprovar que o **fluxo atual** de pedidos — registrar pedido, preparo paralelo em cozinha e bar, consolidação de “pronto” e notificação ao cliente — roda de forma confiável em um **ambiente cloud semelhante a produção**, sem adicionar novas funcionalidades de negócio para o restaurante.

Esta iniciativa existe para que o time possa executar e integrar os projetos em cloud, com serviços containerizados e dependências orquestradas. O beneficiário principal é o time de desenvolvimento; a operação do restaurante se beneficia indiretamente quando o mesmo fluxo deixa de depender apenas da máquina do desenvolvedor.

## Objetivos

- Demonstrar o fluxo ponta a ponta de pedidos em ambiente cloud: do envio do pedido à conclusão em cozinha/bar até a entrega da notificação.
- Permitir que o time de desenvolvimento implante e valide o produto atual (quatro serviços) como um sistema único executável em cloud.
- Estabelecer um caminho mínimo e documentado de “funciona na minha máquina” para “funciona em cloud”, alinhado ao comportamento descrito no README.
- Concluir o piloto sem ampliar o escopo funcional (sem novas capacidades para garçom, cozinha ou cliente).

**Resultado alvo:** O time de desenvolvimento valida que o E2E em cloud corresponde ao comportamento de negócio esperado para um pedido representativo (itens de cozinha, itens de bar, ambas as estações concluídas, notificação enviada).

**Prazo:** Uma única fase MVP (piloto); sem exigência de rollout multiambiente neste PRD.

## Histórias de Usuário

### Time de desenvolvimento (principal)

- Como **desenvolvedor**, quero implantar todos os serviços e dependências em cloud para validar integrações sem depender apenas de setup local manual.
- Como **desenvolvedor**, quero um runbook curto para que outro membro do time repita a subida em cloud sem conhecimento tribal.
- Como **desenvolvedor**, quero executar um cenário smoke (criar pedido, marcar cozinha e bar prontos, receber notificação) para confirmar que o fluxo de produto está íntegro em cloud.

### Operação do restaurante (secundário, indireto)

- Como **equipe de cozinha/bar** (via APIs existentes), quero que os pedidos apareçam e possam ser concluídos em cloud como hoje, para que o piloto não mude a forma de marcar itens prontos.
- Como **garçom** (via API de pedido existente), quero registrar pedidos com mesa e observações nos itens para que a validação do piloto use payloads realistas.

### Personas fora do escopo neste MVP

- Clientes com novos canais de notificação, gestores com dashboards ou garçons com novas telas de status **não** estão no escopo.

## Funcionalidades Principais

### 1. Stack de produto executável em cloud (MVP)

**O quê:** O conjunto completo dos microserviços existentes (order, kitchen, bar, notification) mais mensageria, persistência e cache exigidos pelo fluxo atual do README, executáveis como um único deploy coordenado em cloud.

**Por quê:** Sem isso, o time não consegue executar trabalho de integração em cloud nem comprovar prontidão de produção do produto atual.

**Comportamento (nível produto):**

- Os quatro serviços de negócio sobem e conectam às dependências em cloud.
- Um novo pedido com itens de cozinha e bar é propagado para ambas as estações.
- Marcar cada estação como concluída atualiza o estado central do pedido.
- Quando ambos os lados estão concluídos, o caminho de notificação dispara como hoje.

### 2. Roteiro de validação do piloto

**O quê:** Caminho de aceitação definido que o time de desenvolvimento executa após o deploy.

**Por quê:** “Pronto para produção” neste MVP significa sucesso E2E demonstrável, não polimento aberto de infraestrutura.

**Comportamento:**

- Passos documentados: criar pedido → concluir bar → concluir cozinha → confirmar resultado da notificação.
- Verificação explícita das regras de negócio do README (ex.: pedido deve ter ao menos um item em bar ou cozinha; ambas as estações devem chegar a “pronto” antes da notificação).

### 3. Repasse operacional enxuto

**O quê:** Documentação mínima sobre quem opera o piloto, como desmontar e quais são as limitações.

**Por quê:** O piloto rápido troca automação por velocidade; a documentação reduz dependência de uma pessoa e uso indevido como “produção”.

**Comportamento:**

- Limitações conhecidas declaradas (ambiente único, sem promessa de HA, sem features novas).
- Critério claro de “sucesso” para sign-off.

## Experiência do Usuário

### Jornada principal: validação em cloud pelo time de desenvolvimento

1. Desenvolvedor prepara acesso ao ambiente cloud (credenciais, namespace/projeto, cotas).
2. Desenvolvedor sobe a stack containerizada conforme o runbook (serviços + dependências).
3. Desenvolvedor envia pedido de exemplo (garçom, mesa, itens de cozinha e bar com observações).
4. Desenvolvedor marca pedido do bar e da cozinha como prontos (em qualquer ordem), pelos fluxos existentes.
5. Desenvolvedor verifica entrega da notificação e estado central do pedido como concluído.
6. Desenvolvedor registra resultado do piloto (aprovado/reprovado, anomalias) para o time.

### Jornada secundária: repetibilidade por outro desenvolvedor

1. Segundo desenvolvedor segue o mesmo runbook sem ajuda do autor.
2. Segundo desenvolvedor obtém o mesmo resultado E2E ou registra lacunas em Questões em Aberto / trabalho futuro.

### Princípios de UX para este MVP

- **Sem mudança** na forma como cozinha, bar e pedido interagem com o produto, além de URL/credenciais do ambiente.
- **Clareza acima de polimento:** o runbook prioriza passos explícitos em vez de automação opaca.
- **Limites honestos:** fica claro o que o piloto *não* garante (SLA de disponibilidade, multiambiente, escala).

## Restrições Técnicas de Alto Nível

- O deploy deve usar serviços de aplicação **containerizados**.
- As integrações entre serviços devem rodar em ambiente **orquestrado em cloud** (ex.: orquestração classe Kubernetes) adequado ao aprendizado e trabalho de integração do time.
- O MVP deve suportar o **padrão de integração atual** (mensageria assíncrona entre order, kitchen, bar e notification; persistência e cache conforme os serviços existentes).
- **Nenhuma API de negócio nova nem feature voltada ao usuário** nesta release.
- O piloto pode colocar dependências com estado no cluster por velocidade; serviços gerenciados em cloud são opcionais e fora do MVP, salvo se indispensáveis para E2E.
- Segredos e credenciais não devem ser commitados no repositório; o time usa gestão de segredos adequada ao ambiente (detalhes na TechSpec).

## Não Objetivos (Fora do Escopo)

- Novas capacidades de produto para o restaurante (painel do garçom em tempo real, cardápio estruturado, alteração de pedido, priorização, SMS ao cliente, analytics para gestão).
- Alta disponibilidade, multirregião, políticas de autoscaling ou disaster recovery.
- Pipeline completo de CI/CD ou ambientes separados de staging/produção.
- Plataforma completa de observabilidade (APM, tracing distribuído, suites de alerta) — além do necessário para depurar falhas do piloto.
- Padrão empacotado reproduzível de plataforma (chart como produto de longo prazo, golden paths para todo desenvolvedor) — adiado salvo nova iniciativa aprovada.
- Corrigir todos os gaps conhecidos entre README e implementação, exceto se bloquearem a aceitação E2E do piloto (tratar separadamente se não bloquear).

## Plano de Entrega por Fases

### MVP (Fase 1) — Piloto rápido em cloud

**Inclui:**

- Imagens de container para order, kitchen, bar e notification.
- Deploy orquestrado das dependências necessárias para E2E.
- Runbook + cenário de validação smoke.
- Critério de sign-off: E2E aprovado em cloud pelo time de desenvolvimento.

**Critérios de sucesso para encerrar o MVP:**

- Pelo menos uma execução E2E bem-sucedida documentada em cloud.
- Segundo desenvolvedor consegue repetir OU lacunas são registradas com responsável.
- Documento de limitações publicado junto ao runbook.

### Fase 2 (futuro, fora deste PRD)

- Deploys empacotados reproduzíveis para paridade local e cloud.
- Serviços com estado gerenciados e promoção de ambientes (staging/prod).
- CI/CD e monitoramento operacional.

### Fase 3 (futuro, fora deste PRD)

- Novas funcionalidades de negócio sobre plataforma cloud endurecida.
- Operação orientada a SLA e escala.

## Métricas de Sucesso

| Métrica | Meta (MVP) |
|---------|------------|
| Taxa de sucesso E2E em cloud | 100% no cenário smoke documentado durante a aceitação |
| Tempo para novo dev concluir o runbook | ≤ 1 dia útil (com acessos provisionados) |
| Delta de features de negócio | 0 capacidades novas voltadas ao usuário |
| Cobertura do fluxo crítico | Criar pedido → concluir bar → concluir cozinha → notificação |
| Documentação do piloto | Runbook + limitações publicados antes do sign-off |

## Riscos e Mitigações

| Risco | Mitigação |
|-------|-----------|
| Piloto tratado como produção sem endurecimento | Rotular entrega como piloto; listar não objetivos; planejar follow-up para stack reproduzível |
| E2E falha por premissas só locais | Smoke test amarrado às regras do README; registrar falhas com passos de reprodução |
| Conhecimento concentrado na subida | Exigir segunda execução por outra pessoa ou walkthrough gravado |
| Creep de escopo (features novas durante infra) | Não objetivo explícito: sem features novas; PRD separado para evoluções de negócio |
| Dependência de passos manuais em cloud | Aceitar no piloto; capturar fricção para empacotamento na Fase 2 |

## Registros de Decisão de Arquitetura

- [ADR-001: Piloto Rápido para Produção em Cloud](adrs/adr-001.md) — Adotar piloto em cloud com automação mínima para validar E2E o mais rápido possível; adiar empacotamento reproduzível e divisão com stateful gerenciado.
- [ADR-005: Ambiente Local com Docker e WSL](adrs/adr-005.md) — Ambiente local executado via Docker Compose dentro do WSL2; piloto cloud permanece em Kubernetes.

## Questões em Aberto

- Qual provedor de cloud e cluster são designados para o piloto (padrão do time vs ad hoc)?
- Os gaps README vs implementação (ex.: tratamento de lista vazia, nomenclatura de rotas) bloqueiam o sign-off do piloto ou são dívida conhecida aceita?
- Quem assume custo contínuo de cloud e ciclo de vida do namespace após o sign-off?
- O e-mail de notificação em cloud é aceitável apenas com caixas de teste, ou há política de destinatário para demo?
