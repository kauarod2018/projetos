---
title: Fluxo de Mensagens e Copywriting do Chatbot
type: copywriting
project: "[[00 - Visao Geral (MOC)]]"
tags:
  - copywriting
  - chatbot
  - whatsapp
  - ux-writing
  - ia
created: 2026-12-10
---

# Fluxo de Mensagens e Copywriting do Chatbot

Voltar para: [[00 - Visao Geral (MOC)]] | Ver também: [[01 - Estudo de Viabilidade, Riscos, Gargalos e Ganhos]]

---

## Regras de Ouro do Copywriting no WhatsApp

1. **Mensagens curtas (máx. 3–4 linhas):** Ninguém lê textão no WhatsApp depois de comer.
2. **Tom humano, nunca robótico:** Evite *"Prezado cliente, digite a opção desejada"*. Use o primeiro nome do cliente e o nome da loja.
3. **Sem linguagem de "censura":** Nunca diga *"só avalie se gostou"*. O fluxo de nota baixa é posicionado como **atendimento prioritário para resolver o problema na hora**.
4. **Uma pergunta por vez:** Facilita a resposta em 2 segundos.

---

## Cenário 1: Disparo Inicial (Canal A — Cardápio Próprio / PDV)

**Gatilho:** 30 a 45 minutos após o status `entregue` (configurável por loja).

> Oi, **[Nome]**! Aqui é da **[Nome da Loja]** 😊
>
> Passando rapidinho pra saber se chegou tudo certinho com o seu pedido hoje.
>
> De **1 a 5**, que nota você dá pra sua experiência? *(Pode responder só com o número ou contar como foi!)*

*(Se usar WhatsApp Cloud API Oficial, pode usar **Lista/Botões Interativos** com 5 opções: `5 - Amei 🤩`, `4 - Muito bom 🙂`, `3 - Mais ou menos 😐`, `2 - Ruim 😕`, `1 - Péssimo 😞` — aumenta a taxa de resposta em até 30%.)*

---

## Cenário 2: Entrada via QR Code (Canal B — Embalagem iFood / Balcão / Mesa)

**Mensagem pré-preenchida pelo cliente ao escanear o QR Code:**
> `Oi! Quero avaliar meu pedido e liberar meu mimo [IFD-84A2]`

**Resposta imediata do Bot:**
> Oi! Que bom te ver por aqui na **[Nome da Loja]** 🙌
>
> Pra liberar seu **[cupom de 10% OFF / refrigerante grátis]** pro próximo pedido, leva só 10 segundos:
>
> De **1 a 5**, o que você achou do seu pedido hoje?

*(Nota: o cupom é entregue independentemente da nota, para manter ética e evitar revolta — mas a bifurcação define se o próximo passo é link de avaliação ou suporte prioritário.)*

---

## Cenário 3: Cliente Promotor (Notas 4 ou 5)

### Variação 3A — Origem: Cardápio Próprio / Loja Física / Mesa → Google Maps

> Que notícia boa, **[Nome]**! Ficamos muito felizes que você curtiu ❤️
>
> Como somos um negócio local, uma avaliação sua no Google ajuda **demais** a gente a continuar crescendo.
>
> Consegue deixar 5 estrelinhas lá rapidinho? Leva menos de 15 segundos 👇
> **[LINK_DIRETO_GOOGLE_MAPS]**
>
> *(Se veio por QR Code com mimo)*: Ah, e seu cupom já está liberado: **`VOLTE10`** (válido por 15 dias) 🎁

### Variação 3B — Origem: iFood / Marketplace → Avaliação no App

> Que demais saber disso, **[Nome]**! A equipe aqui da **[Nome da Loja]** fica super feliz ❤️
>
> No iFood, a sua avaliação ajuda muito a manter nossa loja bem recomendada pra outros clientes.
>
> Se puder dar aquela força avaliando seu pedido lá no app, a gente agradece demais 👇
> **[LINK_PEDIDOS_IFOOD]**
>
> *(Se veio por QR Code com mimo)*: E como prometido, aqui está seu cupom pro próximo pedido direto com a gente: **`VOLTE10`** 🎁

---

## Cenário 4: Cliente Detrator / Insatisfeito (Notas 1, 2 ou 3)

> [!important] Regra Crítica
> **Nenhum link de avaliação pública é enviado aqui.** O foco total é acolhimento imediato, coleta do motivo e acionamento do gerente.

### Passo 4.1 — Se o cliente mandou apenas a nota (ex: "2" ou "não gostei")

> Poxa, **[Nome]**, sinto muito mesmo por isso! 😔
>
> Isso não é o padrão que a gente quer entregar na **[Nome da Loja]** e eu quero resolver isso pra você **agora**.
>
> Pode me contar rapidinho o que aconteceu? *(ex: atraso, veio frio, item errado...)*

### Passo 4.2 — Assim que o cliente descreve o problema (ou se já reclamou na 1ª mensagem)

> Obrigado por avisar, **[Nome]**. Já passei sua mensagem com **prioridade máxima** direto pro gerente da loja! 🚨
>
> Ele vai te chamar em instantes pra resolver isso da melhor forma possível. Peço desculpas novamente pelo transtorno.

---

## Cenário 5: Alerta de Crise (WhatsApp do Gerente / Dono)

**Disparo imediato** para o número do responsável cadastrado na loja:

> 🚨 **ALERTA DE CRISE — [Nome da Loja]**
>
> • **Cliente:** [Nome] ([Telefone])
> • **Origem:** [iFood / Cardápio Próprio / Mesa]
> • **Nota:** [1/5] ⭐
> • **Motivo (Resumo IA):** _"[Resumo objetivo em 1 linha, ex: Hambúrguer chegou frio e faltou a batata frita]"_
> • **Mensagem original:** _"[Texto exato do cliente]"_
>
> 👉 **Assumir conversa agora (1 clique):**
> `https://wa.me/5511988887777?text=Oi%20[Nome],%20sou%20o%20gerente%20da%20[Loja].%20Acabei%20de%20ver%20o%20que%20aconteceu%20com%20seu%20pedido%20e%20quero%20resolver%20agora!`
>
> ✅ Quando resolver, responda **`OK [ID_ALERTA]`** aqui ou marque no painel.

> [!tip] Por que o link `wa.me` pré-preenchido é matador?
> O gerente está na correria da cozinha. Ele não precisa abrir painel web, fazer login nem digitar texto. Ele toca no link, o WhatsApp abre já com a mensagem de desculpas pronta e ele só aperta Enviar.

---

## Cenário 6: Fallback de Timeout (Gerente Não Respondeu em 10 min)

**Gatilho:** 10 minutos após o Alerta de Crise, se `status == 'open'` (gerente não clicou/assumiu).

**Mensagem para o Cliente (estanca a sangria):**
> Oi **[Nome]**, sei que estamos no horário de pico aqui na cozinha e o gerente ainda está finalizando um atendimento, mas não quero te deixar esperando!
>
> Pra pedir desculpas pelo ocorrido hoje, já liberei um cupom especial de **[R$ 15 OFF / Frete Grátis]** na sua conta: **`DESCULPA15`**.
>
> Assim que possível nossa gerência também vai falar com você por aqui, combinado? 🙏

---

## Cenário 7: Pós-Resolução (Follow-up Opcional)

**Gatilho:** 2 horas após o gerente marcar o alerta como `resolved`.

> Oi, **[Nome]**! Passando só pra confirmar: conseguimos resolver direitinho o seu problema hoje?
>
> Se ficou tudo certo e você se sentir à vontade, ficamos muito gratos se puder atualizar sua impressão sobre a gente. Obrigado pela paciência e confiança! ❤️

---

## Cenário 8: Relatório Semanal Anti-Churn (WhatsApp do Lojista)

**Gatilho:** Toda segunda-feira às 10h00 (enviado automaticamente para o dono da loja).

> 📊 **Resumo da Semana — [Nome da Loja]**
>
> Olha o que o seu pós-venda automático fez nos últimos 7 dias:
>
> ✅ **142** clientes responderam à pesquisa
> ⭐ **129** clientes satisfeitos (notas 4 e 5) direcionados para avaliar
> 🛡️ **13** reclamações interceptadas no privado antes de virarem nota baixa
> ⚡ Tempo médio de resolução: **6 min**
>
> Quer ajustar alguma mensagem ou cupom? Acesse seu painel: [LINK_PAINEL]

---

## Prompt de Classificação IA (NLP + Detecção de Ironia)

Para evitar que respostas como *"nota 10 pro atraso de 2 horas"* sejam classificadas como promotoras, o backend chama o LLM com saída estruturada (JSON):

```json
{
  "system": "Você é um classificador de satisfação de clientes de delivery/comércio. Analise a mensagem do cliente considerando ironia, sarcasmo e contexto. Retorne APENAS JSON válido.",
  "schema": {
    "score": "integer 1..5 ou null se não for possível inferir",
    "sentiment": "promoter | detractor | neutral | unclear",
    "is_sarcastic": "boolean",
    "has_complaint_details": "boolean",
    "complaint_summary": "string curta em português (máx 120 chars) ou null",
    "category": "atraso | temperatura | item_errado | atendimento | qualidade | outro | null"
  }
}
```
