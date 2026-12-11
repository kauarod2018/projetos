---
title: Estudo de Viabilidade, Riscos, Gargalos e Ganhos
type: analysis
project: "[[00 - Visao Geral (MOC)]]"
tags:
  - viabilidade
  - riscos
  - gargalos
  - negocios
  - saas
created: 2026-12-10
---

# Estudo de Viabilidade, Riscos, Gargalos e Ganhos

Voltar para: [[00 - Visao Geral (MOC)]]

---

## 1. O que pode dar CERTO (Forças e Ganhos)

### Por que esse negócio tem tração real
1. **Dor ligada diretamente ao caixa:** No Google Maps (busca local) e no iFood (algoritmo de vitrine e selo Super Restaurante), sair de 4.4 para 4.8 aumenta organicamente a taxa de clique e pedido sem gastar 1 real a mais em tráfego pago.
2. **Assimetria psicológica clara:** Sem automação, apenas clientes furiosos vão avaliar. Automatizar o pedido de feedback no momento de pico de satisfação (30 min após comer) inverte o jogo rapidamente.
3. **Pitch de venda extremamente simples:** Dono de restaurante não quer ouvir sobre "NLP, Webhooks e SaaS". Ele entende na hora: *"Eu blindo sua nota no Google/iFood e te aviso no WhatsApp na hora que um cliente reclamar, antes dele te dar 1 estrela."*
4. **Canal nativo no Brasil (WhatsApp):** Taxa de abertura acima de 80%–90% (comparado a <15% de e-mail ou SMS).
5. **Efeito viral passivo (PLG):** Cada QR Code impresso na embalagem ou display de mesa com um discreto *"Atendimento inteligente por [SuaMarca]"* vira outdoor gratuito para outros comerciantes que comem ali.
6. **Alta margem e espaço para upsell (Expansão de LTV):**
   - **Plano Base (R$ 97–147/mês):** Filtro de reputação + QR Codes + Alerta de crise.
   - **Plano Pro (R$ 197–297/mês):** Reativação automática de clientes inativos ("faz 15 dias que você não pede, toma 10% OFF") + Resposta automática com IA às avaliações do Google Meu Negócio.

### Projeção Simples de Ganhos (Unit Economics)

| Cenário | Clientes Ativos | Ticket Médio | MRR (Receita Mensal) | Custo Infra Estimado | Margem Bruta Aprox. |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Validação** | 10 lojas | R$ 97 | R$ 970 | ~R$ 80 | ~92% |
| **Tração Inicial** | 50 lojas | R$ 147 | R$ 7.350 | ~R$ 250 | ~96% |
| **Micro-SaaS Lucrativo** | 150 lojas | R$ 147 | R$ 22.050 | ~R$ 600 | ~97% |
| **Escala SMB** | 400 lojas | R$ 167 | R$ 66.800 | ~R$ 1.800 | ~97% |

*(Obs.: Custos de infra não incluem tráfego pago/aquisição CAC nem taxas de API Oficial do WhatsApp caso sejam repassadas ou absorvidas — ver [[02 - Arquitetura Enxuta do MVP]].)*

---

## 2. O que pode dar ERRADO (Riscos Críticos e Mitigações)

### 🔴 Risco 1: Política Anti-"Review Gating" do Google
> [!danger] Risco Regulatório / Plataforma
> As diretrizes do Google Business Profile proíbem explicitamente **Review Gating** (selecionar apenas clientes satisfeitos para enviar o link de avaliação e bloquear insatisfeitos). Se detectado ou denunciado, o Google pode apagar avaliações recentes ou suspender o perfil da loja.

- **Como mitigar no produto:**
  - Nunca use textos que digam *"só avalie se gostou"* ou que escondam o direito de avaliar.
  - Posicione o fluxo como **Pesquisa de Satisfação + Suporte Imediato (SAC Rápido)**:
    - Nota 4–5: Agradece e convida a deixar um depoimento público (link direto).
    - Nota 1–3: Ativa imediatamente o fluxo de suporte/resolução de problema. A prioridade é resolver a dor ali na hora — e não "censurar" o cliente.
  - Em marketing/landing page do SaaS, venda como **"Gestão de Experiência e Recuperação de Clientes"**, nunca como *"esconda avaliações negativas"*.

### 🔴 Risco 2: Banimento do Número de WhatsApp da Loja
> [!warning] Risco de Churn Imediato
> Usar APIs não-oficiais (Evolution API / Z-API / Baileys) para disparar dezenas de mensagens ativas por noite para clientes que não salvaram o contato gera denúncias de spam e **banimento do chip**. Se o restaurante perder o WhatsApp principal de vendas por causa do seu sistema, ele cancela e queima sua reputação.

- **Como mitigar:**
  - **Opção A (Mais segura — Recomendada):** Usar a **WhatsApp Cloud API Oficial da Meta** com templates da categoria *Utility* (Utilidade). No Brasil, conversas iniciadas pelo cliente (QR Code) têm **janela gratuita de 24h**, e templates de utilidade custam centavos (~R$ 0,04 a R$ 0,08). Risco de banimento quase zero se houver opt-in/contexto de pedido.
  - **Opção B (MVP com Evolution API):** Exigir que o lojista conecte um **número secundário dedicado ao Pós-Venda/SAC** (nunca o número principal de pedidos), aplicar rate-limit, variação de texto (spintax) e respeitar horário comercial.

### 🔴 Risco 3: Dependência do Chat Interno do iFood
> [!danger] Armadilha Técnica e Contratual
> 1. A API oficial do iFood exige cadastro como parceiro homologado e tem regras rígidas sobre uso do chat.
> 2. Os Termos do iFood **proíbem** usar o chat interno para desviar clientes para fora da plataforma (WhatsApp próprio / cardápio próprio). Fazer isso de forma automatizada pode causar advertência ou suspensão da loja no iFood.

- **Como mitigar:**
  - **Corte isso do MVP.** Não prometa automação de chat do iFood na v1.
  - Para pedidos do iFood, use exclusivamente o **QR Code físico na embalagem** (panfleto/adesivo), que já é prática comum de mercado e inicia conversa *inbound* (gratuita na Meta API).

### 🟡 Risco 4: Baixa Taxa de Scan do QR Code (Fricção)
O cliente recebe o pedido, está com fome e joga a sacola fora. Um QR Code genérico escrito *"Avalie nosso atendimento"* converte menos de **2%**.
- **Como mitigar:**
  - O QR Code precisa de um **gatilho de recompensa imediata** (Isca): *"Escaneie para ganhar 1 refrigerante / sobremesa / 15% OFF no próximo pedido (leva 15 segundos)"*.
  - Seu SaaS deve entregar **templates prontos de artes para gráfica/adesivo** no painel, porque o lojista não sabe fazer design.

### 🟡 Risco 5: Lojista Ignora o Alerta de Crise na Hora do Pico
Sexta-feira às 20h30, a cozinha está pegando fogo. O bot intercepta um cliente bravo ("pizza chegou fria e revirada") e manda o alerta pro dono. O dono só vê no sábado às 11h. Resultado: o cliente ficou no vácuo, ficou ainda mais furioso e deu 1 estrela no Google e no iFood.
- **Como mitigar:**
  - **Regra de Timeout (SLA Automático):** Se o gerente não clicar/assumir em **10 minutos**, o bot envia automaticamente uma mensagem de desculpas + um **cupom automático de compensação** pré-aprovado pelo dono (ex: R$ 15 OFF ou frete grátis) para estancar a sangria na hora.

### 🟡 Risco 6: Churn Elevado em Pequenos Comércios (SMB)
Pequeno comerciante corta qualquer assinatura que "ele não vê funcionando".
- **Como mitigar:**
  - **Relatório Semanal Automático no WhatsApp do Dono** toda segunda-feira às 10h: mostra em 4 linhas quantas pesquisas foram feitas, quantos clientes foram mandados pro Google Maps e quantas reclamações foram barradas no privado. Isso gera sensação constante de ROI.

---

## 3. Principais Gargalos (Onde o Projeto Pode Travar)

| Gargalo | Descrição do Problema | Solução Pragmática para o MVP |
| :--- | :--- | :--- |
| **1. Fragmentação de PDVs no Brasil** | Cada restaurante usa um sistema diferente (Anota AI, Goomer, Cardápio Web, Saipos, Consumer, Delivery Much, planilhas). Integrar com todos é impossível no início. | Começar com **3 entradas universais**: (1) QR Code físico (funciona para 100% das lojas sem integração), (2) Webhook genérico / Make / n8n, e (3) integração nativa com apenas **1 ou 2 plataformas dominantes** do seu nicho piloto. |
| **2. Onboarding Complexo** | Dono de pizzaria não sabe o que é "Webhook", "API Key" ou "Token". Se o setup exigir isso, ele trava e pede reembolso. | Fazer **Onboarding Assistido ("Done-For-You")** nos primeiros 30 clientes (chamada de 15 min no WhatsApp/Meet onde você configura tudo para ele). |
| **3. Interpretação de Respostas (NLP / Ironia)** | Cliente não responde só "5" ou "1". Ele manda áudio, figurinha, ou ironia: *"Nota 10 pra demora de 2 horas"*. | Usar um LLM ultrabarato (ex: `gemini-2.5-flash` ou `gpt-4o-mini`) com prompt estruturado em JSON para classificar sentimento real + nota inferida. Para áudios, transcrever antes ou pedir educadamente texto no MVP. |
| **4. Qualidade dos Dados (Google Link)** | Muitos lojistas não sabem pegar o link direto que abre o modal de avaliação do Google Maps (Place ID). | Automatizar no cadastro: o lojista busca o nome da loja na API do Google Places e o sistema gera automaticamente o link `https://search.google.com/local/writereview?placeid=SEU_PLACE_ID`. |
| **5. Custo de Aquisição (CAC)** | Vender SaaS de R$ 97/mês com vendedor humano (outbound caro) não fecha a conta se o churn for alto. | Vender via **demonstração ao vivo no WhatsApp** (o lead testa o bot no próprio celular em 30 segundos), parcerias com gráficas de embalagens/adesivos e agências de tráfego local para restaurantes. |

---

## 4. Resumo: O que Faz Esse Projeto Vencer

1. **Foco em Resultado Visível:** O dono não compra um dashboard que ele nunca vai abrir; ele compra **notificações de crise salvas** e **relatório semanal no WhatsApp**.
2. **Zero Fricção no Setup:** QR Code + arte pronta para imprimir já entrega valor no Dia 1, mesmo sem integração de PDV.
3. **Resolução Automática (Timeout):** Não depender 100% de o dono estar olhando o celular no horário de pico.
4. **Segurança Jurídica e de Canal:** Respeitar regras do WhatsApp Oficial e evitar linguagem de "censura de reviews" no Google.
