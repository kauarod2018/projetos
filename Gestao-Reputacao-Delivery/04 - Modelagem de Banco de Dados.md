---
title: Modelagem de Banco de Dados (PostgreSQL / Supabase)
type: database
project: "[[00 - Visao Geral (MOC)]]"
tags:
  - banco-de-dados
  - postgresql
  - supabase
  - sql
  - mvp
created: 2026-12-10
---

# Modelagem de Banco de Dados (PostgreSQL / Supabase)

Voltar para: [[00 - Visao Geral (MOC)]] | Ver também: [[02 - Arquitetura Enxuta do MVP]]

---

## 1. Diagrama Entidade-Relacionamento (ER)

```mermaid
erDiagram
    STORES ||--o{ QR_CODES : "possui"
    STORES ||--o{ ORDERS : "recebe"
    STORES ||--o{ INTERACTIONS : "registra"
    STORES ||--o{ CRISIS_ALERTS : "dispara"

    QR_CODES ||--o{ INTERACTIONS : "origina"
    ORDERS ||--o| INTERACTIONS : "dispara"
    INTERACTIONS ||--o{ MESSAGES : "contem"
    INTERACTIONS ||--o| CRISIS_ALERTS : "gera"

    STORES {
        uuid id PK
        uuid owner_user_id
        text name
        text short_code UK
        text google_review_url
        text ifood_store_url
        text manager_whatsapp
        int dispatch_delay_min
        int crisis_timeout_min
        text fallback_coupon_code
        text webhook_token UK
        boolean active
    }

    QR_CODES {
        uuid id PK
        uuid store_id FK
        text code UK
        text channel_origin
        text label
        text incentive_coupon
        int scan_count
    }

    ORDERS {
        uuid id PK
        uuid store_id FK
        text external_order_id
        text channel_origin
        text customer_name
        text customer_phone
        jsonb items_json
        text status
        timestamptz delivered_at
    }

    INTERACTIONS {
        uuid id PK
        uuid store_id FK
        uuid order_id FK
        uuid qr_code_id FK
        text customer_name
        text customer_phone
        text channel_origin
        text state
        int rating_score
        text sentiment
        text complaint_category
        text complaint_summary
        boolean review_link_sent
        timestamptz created_at
    }

    MESSAGES {
        uuid id PK
        uuid interaction_id FK
        text direction
        text body
        text wa_message_id
        timestamptz created_at
    }

    CRISIS_ALERTS {
        uuid id PK
        uuid store_id FK
        uuid interaction_id FK
        text status
        boolean timeout_fallback_sent
        timestamptz alerted_at
        timestamptz resolved_at
    }
```

---

## 2. Schema SQL Completo (Pronto para Supabase)

```sql
-- Extensões necessárias
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Enums para manter integridade de dados
CREATE TYPE channel_origin_enum AS ENUM (
  'own_menu',     -- Cardápio próprio / PDV (Anota AI, Goomer, Cardápio Web, etc.)
  'ifood',        -- Marketplace iFood (via QR Code)
  'rappi',        -- Marketplace Rappi (via QR Code)
  'in_store',     -- Balcão / Loja física
  'table',        -- Mesa
  'other'
);

CREATE TYPE interaction_state_enum AS ENUM (
  'scheduled',          -- Aguardando delay de 30 min pós-entrega
  'awaiting_rating',    -- Pesquisa enviada, aguardando nota
  'awaiting_details',   -- Detrator: aguardando motivo da reclamação
  'promoter_sent',      -- Promotor: link de avaliação pública enviado
  'crisis_escalated',   -- Detrator: alerta enviado ao gerente
  'resolved',           -- Crise resolvida pelo gerente
  'expired'             -- Cliente não respondeu em 24h
);

CREATE TYPE alert_status_enum AS ENUM (
  'open',
  'in_progress',
  'resolved',
  'timed_out'
);

-- 1. LOJAS (Clientes B2B do SaaS)
CREATE TABLE stores (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_user_id UUID NOT NULL, -- Referência ao auth.users do Supabase
  name TEXT NOT NULL,
  short_code VARCHAR(8) NOT NULL UNIQUE, -- Ex: '84A2' usado nos QR Codes
  google_review_url TEXT,
  ifood_store_url TEXT,
  manager_whatsapp VARCHAR(20) NOT NULL, -- Formato E.164: 5511999999999
  whatsapp_provider VARCHAR(20) NOT NULL DEFAULT 'meta_cloud', -- 'meta_cloud' | 'evolution'
  whatsapp_instance_id TEXT, -- Phone Number ID (Meta) ou Instance Name (Evolution)
  dispatch_delay_min INTEGER NOT NULL DEFAULT 30,
  crisis_timeout_min INTEGER NOT NULL DEFAULT 10,
  fallback_coupon_code TEXT, -- Cupom automático caso gerente não responda no SLA
  webhook_token UUID NOT NULL DEFAULT gen_random_uuid() UNIQUE,
  active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. QR CODES RASTREÁVEIS (Embalagem iFood, Mesa, Balcão)
CREATE TABLE qr_codes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  code VARCHAR(16) NOT NULL UNIQUE, -- Ex: 'IFD-84A2', 'MESA-84A2'
  channel_origin channel_origin_enum NOT NULL,
  label TEXT NOT NULL, -- Ex: 'Adesivo Sacola iFood'
  incentive_coupon TEXT, -- Ex: 'VOLTE10'
  scan_count INTEGER NOT NULL DEFAULT 0,
  active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. PEDIDOS RECEBIDOS VIA WEBHOOK (Canal A)
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  external_order_id TEXT NOT NULL,
  channel_origin channel_origin_enum NOT NULL DEFAULT 'own_menu',
  customer_name TEXT NOT NULL,
  customer_phone VARCHAR(20) NOT NULL,
  items_json JSONB,
  status VARCHAR(30) NOT NULL DEFAULT 'delivered',
  delivered_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (store_id, external_order_id) -- Evita disparo duplicado no mesmo pedido
);

-- 4. INTERAÇÕES DE PÓS-VENDA (Núcleo do Fluxo)
CREATE TABLE interactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  order_id UUID REFERENCES orders(id) ON DELETE SET NULL,
  qr_code_id UUID REFERENCES qr_codes(id) ON DELETE SET NULL,
  customer_name TEXT,
  customer_phone VARCHAR(20) NOT NULL,
  channel_origin channel_origin_enum NOT NULL,
  state interaction_state_enum NOT NULL DEFAULT 'awaiting_rating',
  rating_score SMALLINT CHECK (rating_score BETWEEN 1 AND 5),
  sentiment VARCHAR(20), -- 'promoter' | 'detractor' | 'neutral'
  is_sarcastic BOOLEAN DEFAULT FALSE,
  complaint_category VARCHAR(30), -- 'atraso' | 'temperatura' | 'item_errado' | etc.
  complaint_summary TEXT,
  review_link_sent BOOLEAN NOT NULL DEFAULT FALSE,
  scheduled_for TIMESTAMPTZ,
  sent_at TIMESTAMPTZ,
  responded_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. HISTÓRICO DE MENSAGENS (Auditoria e Contexto de IA)
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  interaction_id UUID NOT NULL REFERENCES interactions(id) ON DELETE CASCADE,
  direction VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),
  body TEXT NOT NULL,
  wa_message_id TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. ALERTAS DE CRISE (Transbordo Humano + SLA)
CREATE TABLE crisis_alerts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  interaction_id UUID NOT NULL UNIQUE REFERENCES interactions(id) ON DELETE CASCADE,
  status alert_status_enum NOT NULL DEFAULT 'open',
  timeout_fallback_sent BOOLEAN NOT NULL DEFAULT FALSE,
  resolution_notes TEXT,
  alerted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  resolved_at TIMESTAMPTZ
);

-- ÍNDICES ESSENCIAIS PARA PERFORMANCE
CREATE INDEX idx_interactions_store_phone_state
  ON interactions (store_id, customer_phone, state);

CREATE INDEX idx_interactions_store_created
  ON interactions (store_id, created_at DESC);

CREATE INDEX idx_crisis_alerts_store_status
  ON crisis_alerts (store_id, status);

CREATE INDEX idx_orders_store_delivered
  ON orders (store_id, delivered_at DESC);
```

---

## 3. Queries de Métricas do Dashboard (e Relatório Semanal)

Com essa modelagem, as métricas principais do MVP saem direto com uma única query rápida:

```sql
SELECT
  COUNT(*) AS total_pesquisas_enviadas,
  COUNT(*) FILTER (WHERE responded_at IS NOT NULL) AS total_respostas,
  ROUND(
    100.0 * COUNT(*) FILTER (WHERE responded_at IS NOT NULL) / NULLIF(COUNT(*), 0),
    1
  ) AS taxa_resposta_pct,
  COUNT(*) FILTER (WHERE review_link_sent = TRUE) AS avaliacoes_positivas_direcionadas,
  COUNT(*) FILTER (WHERE sentiment = 'detractor') AS reclamacoes_interceptadas,
  ROUND(AVG(rating_score), 2) AS nota_media_interna
FROM interactions
WHERE store_id = $1
  AND created_at >= NOW() - INTERVAL '7 days';
```

### Tempo Médio de Resolução de Crises (SLA do Gerente)

```sql
SELECT
  COUNT(*) AS total_alertas,
  COUNT(*) FILTER (WHERE status = 'resolved') AS resolvidos,
  ROUND(
    AVG(EXTRACT(EPOCH FROM (resolved_at - alerted_at)) / 60.0)
    FILTER (WHERE resolved_at IS NOT NULL),
    1
  ) AS tempo_medio_resolucao_min
FROM crisis_alerts
WHERE store_id = $1
  AND alerted_at >= NOW() - INTERVAL '7 days';
```
