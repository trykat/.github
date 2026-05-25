## 👋 Trykat

> ERP moderno em evolução, construído para substituir um sistema legado e unificar múltiplos sistemas operacionais.

---

### 🚀 Sobre

O **Trykat** é um ecossistema de sistemas que, juntos, formam um ERP completo para gestão operacional, comercial e logística.

Atualmente, o projeto convive com um sistema legado, enquanto novas funcionalidades são desenvolvidas de forma modular até sua substituição total.

---

### 🧩 Sistemas

#### 📦 Platform (ERP) — *Novo*
Sistema central do ERP, responsável por concentrar regras de negócio e gestão.

- Gestão de produtos, clientes, pedidos e leads  
- Controle fiscal (ICMS, CFOP, NCM, CEST)  
- Preparação para reforma tributária  
- Gestão de preços, margens e lotes  
- Condições e métodos de pagamento  
- Permissões por empresa  
- Interface moderna (Dark Mode, paginação inteligente)  

---

#### 🚚 Track

Sistema de logística e entregas.

- Gestão de separações e conferência com volumes  
- Expedição de pedidos  
- Aplicativo mobile para operação  
- Controle de KM rodado  
- Transferências entre lojas  
- Entregas futuras com notificações  

---

#### 👥 Partners

Portal para parceiros e arquitetos.

- Gestão de conta e dados  
- Interface responsiva  
- Sistema de indicação  
- FAQ e suporte  

---

#### 🔄 Sync

Camada de integração usada durante a transição do legado e integrações externas.

- Sincronização com sistema legado  
- Integração com marketplaces  
- Otimizações de performance e estabilidade  

---

### ⚙️ Arquitetura

#### ☁️ Infraestrutura

- AWS CloudFormation  
- ECS (containers)  
- RDS (banco relacional)  
- Amplify (frontends)  

---

#### 🔗 Comunicação

- APIs REST entre serviços  
- Processamento assíncrono quando necessário  
- Sync atuando como camada de transição com o legado  

---

### 📊 Evolução

- +200 melhorias recentes  
- Expansão de funcionalidades fiscais e operacionais  
- Consolidação do ERP (Platform)  
- Evolução contínua sem interrupção da operação  

---

### 🛠️ Stack

- Backend: Ruby, Python
- Frontend: TypeScript, JavaScript
- Mobile: Dart (Flutter)
- Infra: AWS
- Scripts: Bash, Github Actions

---

### 📦 Repositórios principais

| Repo | Descrição | Atividade |
|------|----------|----------|
| trykat-erp | ERP central | 🔥 Alta |
| trykat-track | Logística | 🔥 Alta |
| trykat-partners | Portal parceiros | ⚡ Média |
| trykat-sync | Integrações | ⚡ Média |

---

### 🎯 Objetivo

Substituir completamente o sistema legado por uma arquitetura moderna, escalável e desacoplada, mantendo a operação contínua durante toda a transição.

---

### 🧠 Filosofia

- Evoluir sem parar o negócio  
- Modularizar para escalar  
- Desacoplar para manter  
- Construir o novo antes de desligar o antigo  

---

### ⚠️ Status

🚧 Em evolução ativa
