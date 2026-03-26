# 🚀 Omnichannel Platform v3.0

> SaaS de atendimento omnichannel (WhatsApp Oficial/Não-Oficial, Instagram, Facebook, Webchat) com arquitetura distribuída, alta performance e isolamento completo entre clientes.

---

## 📋 Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| **Frontend & BFF** | Next.js 15+ (App Router) + TypeScript |
| **Estilização** | Tailwind CSS + shadcn/ui |
| **Estado Global** | Zustand |
| **Banco de Dados & BaaS** | Supabase (PostgreSQL, Auth, Storage, Realtime) |
| **Mensageria & Filas** | Redis + BullMQ (Node.js Workers) |
| **Infraestrutura** | Docker Swarm + Traefik |

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────┐
│                  Traefik                    │
│         (Proxy / SSL / Load Balancer)       │
└────────────┬────────────────────────────────┘
             │
    ┌────────▼────────┐
    │   Next.js BFF   │  (App Router + Zustand)
    │   (N réplicas)  │
    └────────┬────────┘
             │
    ┌────────▼────────┐      ┌──────────────────┐
    │   BullMQ Queue  │─────▶│  Workers (Node)  │
    │     (Redis)     │      │  (N réplicas)    │
    └─────────────────┘      └────────┬─────────┘
                                      │
                             ┌────────▼─────────┐
                             │    Supabase       │
                             │ (DB + Realtime)   │
                             └──────────────────┘
```

---

## 📦 Épicos

| # | Épico | Status |
|---|---|---|
| 1 | Infraestrutura Resiliente (DevOps & Swarm) | 🔲 Backlog |
| 2 | Motor de Mensageria & Webhooks (Anti-Queda) | 🔲 Backlog |
| 3 | Inteligência de Atendimento e SLA | 🔲 Backlog |
| 4 | Dashboard de Métricas & BI | 🔲 Backlog |
| 5 | Governança e Segurança (Multi-tenant) | 🔲 Backlog |
| 6 | Caixa de Entrada Omnichannel | 🔲 Backlog |
| 7 | Gestão de Contas e Usuários | 🔲 Backlog |

---

## 🚀 Como rodar localmente

```bash
# Clone o repositório
git clone https://github.com/erlancarreira/omnichannel-platform.git
cd omnichannel-platform

# Instale as dependências
npm install

# Configure as variáveis de ambiente
cp .env.example .env.local

# Suba os serviços de infra
docker compose up -d

# Rode o Next.js em desenvolvimento
npm run dev
```

---

## 📐 Padrões de Código

- **Repository Pattern** — toda interação com Supabase em classes de repositório
- **Strategy Pattern** — `sendMessage()` decide entre Meta Cloud API ou Evolution API
- **SRP / DIP (SOLID)** — componentes isolados, adaptadores para provedores externos
- **Clean UI Components** — Zustand acessado de forma atômica, zero re-renders globais

---

## 📄 Licença

MIT © [Erlan Carreira](https://erlancarreira.com.br)
