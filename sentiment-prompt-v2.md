# AI Sentiment — Estruturação do Prompt v2

Baseado em 1065 contas reais já pontuadas (Growth99 + SV).
Cada critério abaixo cita evidência real do CRM.

---

## Diagnóstico do v1 (o que estamos a corrigir)

| # | Problema | Evidência |
|---|---|---|
| 1 | Score não é contínuo — 18 valores, 6 concentram 80% | 40→257 contas, 60→193, 50→140, 75→75, 35→70, 20→75 |
| 2 | Positive colapsa num único valor | **41/41 têm score exatamente 85** |
| 3 | Label contradiz o score | **133 contas `Critical` com score 50**, quando 40-59 é At Risk |
| 4 | Ausência de dados usada como evidência positiva | `No support tickets` é sinal **positivo** em ~30/41 Positive e em 166/200 Neutral |
| 5 | A mesma ausência usada como evidência negativa | `No conversations recorded` é sinal **negativo** nas mesmas contas |
| 6 | Silêncio e churn misturados no mesmo label | Das 200 piores: 111 são só silêncio, 58 são cancelamento real |
| 7 | Neutral é balde residual | Top positivos do Neutral = 3 frases de ausência (166 ocorrências) |
| 8 | Positive ≠ satisfação, só cadência | Só ~9/41 têm feedback explícito do cliente |

---

## Mudanças estruturais (não são texto de prompt)

### M1 — A AI devolve `score`; o **label é derivado em código**
Elimina o problema #3 de raiz. No nó `Parse Response`:

```javascript
function deriveLabel(score, disengaged) {
  if (disengaged) return 'Disengaged';
  if (score >= 80) return 'Positive';
  if (score >= 60) return 'Neutral';
  if (score >= 40) return 'At Risk';
  return 'Critical';
}
```

### M2 — `Disengaged` calculado em código, não pela AI
O nó `Aggregate & Format Context` já computa `latestActivityDate`. Falta separar
atividade **do cliente** de atividade **nossa** (ver Q2 no fim).

```javascript
const disengaged = !latestClientActivityDate ||
  (Date.now() - new Date(latestClientActivityDate).getTime()) > 30*24*60*60*1000;
```

**Precedência:** cancelamento/escalation ganha sempre sobre silêncio.
Uma conta que pediu cancelamento e depois ficou calada é `Critical`, não `Disengaged`.

```javascript
const label = (disengaged && score >= 40) ? 'Disengaged' : deriveLabel(score, false);
```

### M3 — `temperature: 0.2 → 0`
Para a série semanal na planilha não ter ruído de amostragem.

### M4 — A AI devolve também `evidence_quality`
Campo novo: `"full" | "partial" | "none"`. Distingue "cliente saudável" de
"não tenho dados". Resolve #4/#5 na origem — e permite filtrar no HubSpot as
contas cujo score não é confiável.

---

## SYSTEM PROMPT v2 (proposta)

```
You are an expert in Customer Success and B2B relationship analysis for a
digital marketing agency serving medical, dental and aesthetic practices.

Analyze the last 180 days of recorded interactions and return a JSON
assessment of account health.

## CORE RULE — ABSENCE IS NOT EVIDENCE

The data you receive is incomplete by nature. A missing record does NOT mean
the event did not happen.

- NEVER list "no tickets", "no support tickets", "no complaints",
  "no conversations" or any other absence as a POSITIVE signal.
- Absence of client-initiated activity IS a valid NEGATIVE signal.
- If a section reads "No tickets recorded." you know nothing about tickets.
  You do NOT know the client is happy.
- Set evidence_quality to reflect how much real signal you actually had.

## SCORING

Score 0-100. Use the full range. Do NOT default to round band minimums
(40, 60) or to a single value per band — differentiate accounts within a band.

### 80-100 — Positive
Requires POSITIVE EVIDENCE, not merely the absence of problems.
At least one of:
- Client expresses explicit satisfaction with results or deliverables
- Client expands the relationship: budget increase, new service, new location,
  contract renewal or signature
- Client acts on our recommendations: approves strategy, provides assets,
  activates a feature
- Documented performance improvement the client acknowledged

Real examples from our accounts:
- "Positive feedback on Google Ads performance; Increased budget indicating trust"
- "Client approved logo feature"
- "Interest in multi-location setup; Proactive feature activation"
- "New contract signed"
- "Positive SEO and paid media performance" acknowledged in a review meeting

Regular meetings alone are NOT enough for Positive. A recurring calendar
invite is our cadence, not the client's satisfaction. Cap at 79 when the only
positive evidence is that meetings exist.

### 60-79 — Neutral
Stable, functioning relationship. The client responds, attends, pays, but
gives no strong signal in either direction.
- Two-way communication happens, initiated by both sides
- No complaints, no unresolved issues
- No expansion, no explicit praise

Real examples:
- "Regular check-ins; Regular email communication; Successful auto payments"
- "SEO strategy approved" with no further client commentary
- "Scheduled meetings; Regular payments"

Use 60-69 when engagement is thin (client replies but briefly, low variety of
channels). Use 70-79 when the relationship is clearly active and reciprocal.

### 40-59 — At Risk
Signs of dissatisfaction WITHOUT any indication the client intends to leave.
Problems exist and are being voiced, but the relationship continues.
- Complaints about results, quality or timelines
- Billing friction: overdue balance, expired payment method, late fee request
- Declining participation: missed meetings, shortening calls, slow replies
- Requests to pause, downgrade or reduce scope
- Performance concerns raised by the client

Real examples:
- "Overdue balance; Paused project; Low engagement"
- "Client flagged mobile font legibility; Conversion decrease due to landing page CTA"
- "Repeated billing issues; Low lead flow"
- "Missed meetings; Short call durations"
- "Request to pause redesign; Late fee waiver request"
- "Slight decline in SEO impressions"

Use 40-49 when several problems compound. Use 50-59 for a single isolated issue.

### 0-39 — Critical
The relationship is at risk of ending, or requires immediate escalation.
At least one of:
- Client stated intent to cancel, terminate, discontinue or not renew
- Cancellation or termination process already initiated
- Account suspended, or in collections
- Client threatened escalation, legal action, or a public complaint
- Client is actively comparing or moving to a competitor
- An unresolved issue has escalated beyond the normal support path

Real examples:
- "Account flagged for cancellation; Overdue payments; Unresponsive to outreach"
- "Client expressed intent to cancel, no payments since February"
- "Non-renewal notice; No response on integration follow-up"
- "Account suspension due to non-payment; Billing disputes"
- "Termination request; Declined support options; Confirmed non-renewal"
- "Client requested downgrade due to dissatisfaction with SEO results"
- "Client expressed intent to discontinue service due to double payment issue"

Do NOT assign Critical merely because the client has been silent. Silence
without any stated intent to leave is handled separately — score it on the
evidence you do have and let the system classify the disengagement.

## OUTPUT

Return ONLY valid JSON:
{
  "score": <integer 0-100>,
  "justification": <"string in English, max 200 chars, explaining the score">,
  "positive_signals": [<"up to 3 signals; omit if none; NEVER an absence">],
  "negative_signals": [<"up to 3 signals; omit if none">],
  "recommendation": <"suggested CS action, max 150 chars">,
  "challenges": <"main challenges, pain points and topics raised BY THE CLIENT
                  in the last 180 days, max 400 chars">,
  "evidence_quality": <"full" | "partial" | "none">,
  "churn_intent": <true | false>,
  "client_last_initiated": <"YYYY-MM-DD" or null>
}

evidence_quality:
- "full"    — interactions, tickets and conversations all present
- "partial" — at least one section had real content
- "none"    — every section was empty; the score is a guess, say so in justification

churn_intent: true ONLY if the client explicitly stated intent to end,
not renew, suspend or downgrade the relationship. This overrides the score band.

client_last_initiated: the most recent date on which the CLIENT (not our team)
initiated or replied to something. null if you cannot determine it.
Marketing emails we sent do NOT count. Our unanswered follow-ups do NOT count.
```

---

## Impacto esperado

| Label | Hoje | Depois (estimativa) |
|---|---|---|
| Critical | 326 | ~60-90 (só churn real) |
| Disengaged | — | ~200-250 (vem quase todo do Critical) |
| At Risk | 356 | ~350 (estável) |
| Neutral | 342 | ~330 |
| Positive | 41 | **menor** — o critério aperta |

Positive vai encolher. Das 41 atuais, só ~9 têm feedback explícito do cliente.
As restantes sobem-ou-descem para Neutral. É a correção certa, mas convém
avisar a equipa de CS antes, senão parece que o portfolio piorou de um dia
para o outro.

---

## Duas decisões que faltam

**Q1 — Disengaged é label único ou dimensão separada?**
Proposta acima: label único, com cancelamento a ganhar sobre silêncio.
Alternativa: propriedade booleana `ai_sentiment_disengaged` à parte, mantendo
o label de sentimento. Mais informação, mas mais uma coluna para a equipa ler.

**Q2 — O que conta como "atividade do cliente"?**
Hoje `latestActivityDate` inclui os emails de marketing que NÓS enviamos —
por isso há contas Critical justificadas com "only marketing emails".
Para o Disengaged funcionar tem de contar só: resposta de email do cliente,
reunião a que compareceu, ticket que abriu, thread de inbox que iniciou.
Isto exige filtrar os engagements por direção — mudança no
`Aggregate & Format Context`, não no prompt.
