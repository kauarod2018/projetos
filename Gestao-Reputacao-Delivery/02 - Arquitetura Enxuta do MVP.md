---
title: Arquitetura Enxuta e Barata do MVP
type: architecture
project: "[[00 - Visao Geral (MOC)]]"
tags:
  - arquitetura
  - mvp
  - tech-stack
  - custos
  - whatsapp-api
created: 2026-12-10
---

# Arquitetura Enxuta e Barata do MVP

Voltar para: [[00 - Visao Geral (MOC)]] | Ver também: [[04 - Modelagem de Banco de Dados]]

---

## 1. Princípio da Arquitetura

No MVP, o objetivo **não é suportar 10 milhões de mensagens/dia** — é validar com 10 a 50 restaurantes pagantes gastando **menos de R$ 100/mês**, com deploy simples, manutenção por 1 dev e caminho limpo para escalar depois.

### Stack Recomendada (Enxuta + Serverless / Low-Ops)

| Camada | Tecnologia Recomendada | Por quê? | Custo Inicial |
| :--- | :--- | :--- | :--- |
| **Frontend + Backend (API/Webhooks)** | **Next.js (App Router) + TypeScript** na **Vercel** | Um único repositório para Dashboard do Lojista + endpoints de Webhook (PDV e WhatsApp). Deploy automático via Git. | **R$ 0** (Hobby/Free) ou US$ 20/mês (Pro) |
| **Banco de Dados + Auth** | **Supabase (PostgreSQL + Auth)** | Banco relacional robusto, autenticação pronta pro lojista, painel visual e Row Level Security (RLS). | **R$ 0** (Free Tier: 500MB, sobra muito no MVP) |
| **Fila / Delay de Disparo (ex: 30 min)** | **Upstash QStash** (ou Cron + tabela de agendamentos no Postgres) | Permite agendar um POST HTTP para daqui a 30 minutos com retry automático, sem precisar manter worker/Redis rodando 24h. | **R$ 0** (até 500 msg/dia) |
| **IA (Classificação de Nota/Sentimento)** | **Gemini 2.5 Flash** (ou `gpt-4o-mini`) via API | Classifica texto livre, detecta ironia e extrai o resumo da reclamação em JSON estruturado por frações de centavo. | **~R$ 5 a R$ 15/mês** |
| **Mensageria WhatsApp** | **WhatsApp Cloud API Oficial (Meta)** *(Recomendado)* ou **Evolution API** em VPS | Ver comparativo detalhado abaixo. | **Pay-per-use** (Meta) ou **~R$ 35/mês** (VPS) |
| **Geração de QR Code** | Lib `qrcode` (npm) no próprio Next.js | Gera PNG/SVG de alta resolução na hora, sem depender de API paga. | **R$ 0** |

---

## 2. Diagrama de Arquitetura do MVP

```mermaid
flowchart LR
    subgraph Canais["1. Fontes de Entrada"]
        PDV["PDV / Cardápio Próprio\n(Webhook Pedido Entregue)"]
        QR["QR Code na Embalagem\n(wa.me com código rastreável)"]
    end

    subgraph Core["2. Backend (Next.js API / Vercel)"]
        WH_PDV["/api/webhooks/orders"]
        WH_WA["/api/webhooks/whatsapp"]
        AI["Classificador IA\n(Gemini Flash / GPT-4o-mini)"]
        DASH["Dashboard do Lojista\n(Next.js UI)"]
    end

    subgraph Infra["3. Dados e Agendamento"]
        DB[("Supabase PostgreSQL")]
        Q["Upstash QStash\n(Delay 30 min + Timeout 10 min)"]
    end

    subgraph Mensageria["4. WhatsApp"]
        WA["WhatsApp Cloud API\n(ou Evolution API)"]
        CLI["Cliente Final"]
        MGR["WhatsApp do Gerente"]
    end

    PDV --> WH_PDV
    WH_PDV --> DB
    WH_PDV -->|"Agenda +30 min"| Q
    Q -->|"Dispara pesquisa"| WA
    QR -->|"Inicia chat com tag"| WA
    WA <--> CLI
    WA --> WH_WA
    WH_WA --> AI
    AI --> DB
    WH_WA -->|"Nota 4-5: Link Review"| WA
    WH_WA -->|"Nota 1-3: Contenção + Alerta"| WA
    WA --> MGR
    DASH <--> DB
```

---

## 3. Decisão Crítica: WhatsApp Cloud API Oficial vs. Evolution API

| Critério | WhatsApp Cloud API (Oficial Meta) | Evolution API / Z-API (Não-Oficial) |
| :--- | :--- | :--- |
| **Risco de Banimento** | 🟢 Muito baixo (se seguir política de templates) | 🔴 Médio/Alto em disparos ativos |
| **Custo em QR Code (Inbound)** | 🟢 **Gratuito** (janela de serviço de 24h) | 🟡 Custo fixo da VPS (~R$ 35/mês) ou assinatura Z-API (~R$ 99/instância) |
| **Custo em Disparo Ativo (Canal A)** | 🟡 ~R$ 0,04–0,08 por template *Utility* (Brasil) | 🟢 Sem custo por mensagem |
| **Complexidade de Onboarding** | 🟡 Média (Meta Business / Embedded Signup) | 🟢 Baixíssima (escanear QR Code como WhatsApp Web) |
| **Botões Interativos (1 a 5)** | 🟢 Suporte nativo confiável (Listas e Botões) | 🔴 Botões quebram frequentemente no WhatsApp Web |

> [!tip] Recomendação Pragmática para o MVP
> **Comece com a WhatsApp Cloud API Oficial em um único número da sua plataforma** (ou número dedicado por loja via Embedded Signup) para o piloto de QR Code (custo R$ 0 na janela de 24h!).
> - Se o lojista quiser disparar usando **o próprio número dele** no MVP sem burocracia da Meta, ofereça **Evolution API em VPS (Hetzner/Contabo ~R$ 35/mês)** *exclusivamente* em um chip secundário de pós-venda.
> - **Arquitetura desacoplada:** Crie uma interface simples `WhatsAppProvider` (`sendMessage`, `sendTemplate`) no código para trocar entre Evolution API e Meta Cloud API sem reescrever a regra de negócio.

---

## 4. Como Funciona o Rastreamento por QR Code (Sem Integração)

Para o **Canal B (iFood / Balcão / Mesa)**, o QR Code aponta para uma URL do WhatsApp com mensagem pré-preenchida contendo um código curto e amigável:

```text
https://wa.me/5511999999999?text=Oi!%20Quero%20avaliar%20meu%20pedido%20e%20resgatar%20meu%20mimo%20%5BIFD-84A2%5D
```

- `[IFD-84A2]` identifica automaticamente:
  - `IFD` → Origem = `ifood` (ou `MESA`, `BALC`, `PROP`)
  - `84A2` → Código único da loja (`store_code`)
- Quando o cliente envia essa mensagem, o webhook extrai a tag via Regex, identifica a loja e o canal, e já responde imediatamente com a pesquisa de 1 a 5 (dentro da janela gratuita de 24h!).

---

## 5. Estratégia de Integração com PDVs (Sem Virar Refém)

Em vez de construir 15 integrações no MVP, construa em **3 camadas**:
1. **Camada 0 (Dia 1 — Universal):** QR Code + Formulário/Importação rápida (ou botão manual no painel) — atende 100% dos comércios imediatamente.
2. **Camada 1 (Webhook Genérico):** Um endpoint `/api/webhooks/orders/:storeToken` que aceita JSON padronizado. Com **n8n ou Make**, você conecta quase qualquer sistema de delivery em 15 minutos durante o onboarding assistido.
3. **Camada 2 (Pós-Validação):** Construir conectores nativos apenas para os 2 PDVs que mais aparecerem nos seus primeiros 20 clientes pagantes (ex: Cardápio Web, Anota AI, Saipos, Goomer).

---

## 6. Estimativa de Custo Mensal Real do MVP

### Fase 0: Validação (Até 15 lojas, ~3.000 pedidos/mês)
- **Vercel:** R$ 0 (Hobby)
- **Supabase:** R$ 0 (Free Tier)
- **Upstash QStash:** R$ 0 (Free Tier)
- **Gemini 2.5 Flash API:** ~R$ 10/mês
- **VPS Evolution API (opcional) ou Meta Cloud API:** ~R$ 40 a R$ 120/mês
- **Domínio `.com.br`:** ~R$ 3,50/mês (R$ 40/ano)
- **Total Mensal:** **R$ 55 a R$ 135/mês** (se paga com **1 único cliente**!).

### Fase 1: Tração (50 lojas, ~25.000 pedidos/mês)
- **Vercel Pro:** ~R$ 115/mês (US$ 20)
- **Supabase Pro:** ~R$ 145/mês (US$ 25)
- **Upstash QStash:** ~R$ 60/mês
- **LLM API:** ~R$ 50/mês
- **WhatsApp:** Repassado no plano ou ~R$ 150–400/mês (dependendo do mix QR Code gratuito vs. disparo ativo)
- **Total Mensal:** **~R$ 520 a R$ 770/mês** para um faturamento de **~R$ 7.350/mês** (margem > 89%).
