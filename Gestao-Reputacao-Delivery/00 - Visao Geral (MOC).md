---
title: Sistema Inteligente de Gestão de Reputação e Retenção (SaaS B2B)
type: project-moc
status: estudo-validacao
tags:
  - saas
  - b2b
  - delivery
  - whatsapp
  - reputacao
  - mvp
created: 2026-12-10
---

# Sistema Inteligente de Gestão de Reputação e Retenção (SaaS B2B)

> [!abstract] Tese Central do Produto
> Micro-SaaS B2B para restaurantes, deliveries e comércios locais que atua como um **filtro inteligente de pós-venda via WhatsApp**: impulsiona avaliações públicas de clientes satisfeitos (Google Maps / iFood) e intercepta reclamações no privado com alerta em tempo real ao gerente antes que virem avaliações negativas públicas.

---

## Mapa do Projeto (Notas)

- [[01 - Estudo de Viabilidade, Riscos, Gargalos e Ganhos]] — Análise crítica: o que pode dar certo, o que pode matar o projeto, gargalos operacionais/técnicos, mitigações e potencial financeiro.
- [[02 - Arquitetura Enxuta do MVP]] — Stack de baixíssimo custo, diagrama de arquitetura, decisão WhatsApp Oficial vs. Evolution API e estimativa de custos mensais.
- [[03 - Fluxo de Mensagens e Copywriting]] — Roteiros completos de chatbot para todos os cenários (Canal A, QR Code iFood, Promotor, Detrator, Alerta de Crise, Timeout e Relatório Anti-Churn).
- [[04 - Modelagem de Banco de Dados]] — Diagrama ER e schema SQL (PostgreSQL / Supabase) para lojas, QR Codes, pedidos, interações, alertas e métricas.

---

## Resumo Executivo (Veredito Rápido)

| Dimensão | Avaliação | Observação Chave |
| :--- | :---: | :--- |
| **Dor de Mercado** | 🟢 Alta | Nota no Google Maps e iFood impacta diretamente o algoritmo e o faturamento. |
| **Facilidade de Venda (ROI)** | 🟢 Alta | Salvar 2 clientes ou evitar 1 avaliação 1★ já paga a mensalidade (R$ 97–197). |
| **Complexidade Técnica (MVP)** | 🟢 Baixa | Dá para subir um MVP funcional em 2–3 semanas com custo < R$ 100/mês. |
| **Risco de Plataforma (Google/iFood/Meta)** | 🔴 Alto | Review gating (Google), banimento de chip (WhatsApp) e bloqueio de API (iFood). |
| **Atrito de Adoção (Canal iFood)** | 🟡 Médio | QR Code na embalagem exige incentivo forte (cupom/mimo) para converter. |
| **Risco de Churn (SMB)** | 🟡 Médio/Alto | Pequenos comércios cancelam se não virem prova semanal de retorno. |

> [!tip] Veredito Estratégico
> **A ideia tem alto potencial de dar certo**, desde que o MVP **não** dependa da API de chat do iFood no Dia 1 e evite armadilhas de bloqueio (WhatsApp e política do Google). O caminho mais seguro e lucrativo para validar é atacar primeiro **deliveries com cardápio próprio (Anota AI, Goomer, Cardápio Web, Saipos) + lojas locais com QR Code no balcão/embalagem**.

---

## Fluxo Lógico Macro

```mermaid
flowchart TD
    A["Pedido Entregue / Compra Realizada"] --> B{"Qual o Canal?"}
    B -->|"Canal A: Cardápio Próprio / PDV"| C["Webhook / API recebe dados"]
    B -->|"Canal B: iFood / Balcão / Mesa"| D["Cliente escaneia QR Code na embalagem"]

    C --> E["Aguarda Delay (ex: 30 min)"]
    E --> F["Bot dispara pesquisa no WhatsApp"]
    D --> F

    F --> G["IA analisa resposta (Nota 1-5 + Sentimento)"]
    G -->|"Promotor (4 ou 5)"| H{"Origem do Pedido?"}
    G -->|"Detrator (1, 2 ou 3)"| I["Contenção no Privado + Pede detalhes"]

    H -->|"Próprio / Loja Física"| J["Envia link direto Google Maps"]
    H -->|"iFood / Marketplace"| K["Envia link para avaliar no iFood"]

    I --> L["Dispara Alerta de Crise no WhatsApp do Gerente"]
    L --> M{"Gerente assumiu em 10 min?"}
    M -->|"Sim"| N["Gerente resolve e marca como Resolvido"]
    M -->|"Não"| O["Fallback: Bot envia desculpa + cupom automático"]
    N --> P["Bot faz follow-up de encerramento"]
```

---

## Roadmap de Validação Enxuta (Próximos Passos)

- [ ] **Semana 1 — Validação sem código (Concierge):** Escolher 3 a 5 restaurantes/deliveries próximos, imprimir adesivos com QR Code de teste e validar se clientes escaneiam e respondem.
- [ ] **Semana 2 — MVP Técnico:** Subir banco no Supabase + fluxo de webhook (1 PDV piloto, ex: Cardápio Web ou webhook genérico) + WhatsApp + classificação via LLM barata.
- [ ] **Semana 3 — Piloto Gratuito (14 dias):** Rodar em 5 lojas reais acompanhando taxa de resposta, avaliações geradas e tempo de resposta do gerente nos alertas.
- [ ] **Semana 4 — Monetização:** Converter pilotos em pagantes (R$ 97–147/mês) usando o **Relatório Semanal de Valor** como prova de ROI.
