# Cost Curve & Pricing Strategy

## Cost model

| Cost category | Per user / month | Notes |
|---|---:|---|
| Inference — primary (mid + frontier) | $0.71 | $0.384 mid + $0.33 frontier |
| Inference — small triage/cascade | $0.05 | $0.054; displayed rounded |
| Inference subtotal | $0.77 | Exact estimate $0.768 |
| Retry / usage buffer | $0.15 | 20% of inference; assumes ordinary retries and token variance |
| Infrastructure | $0.60 | Placeholder allocation at 10k active users ($6k/month total) |
| Data/storage | $0.25 | Placeholder allocation at 10k active users ($2.5k/month total) |
| Human-in-the-loop / pooled quality review | $0.10 | Placeholder allocation at 10k active users ($1k/month total); not per-output human review |
| **Estimated core AI COGS** | **$1.87** | $0.768 × 1.2 + $0.95 = $1.8716 |

## Cascading Strategy
- **Triage model:** Small tier for message/email classification, urgency, task extraction, due dates, and follow-up matching.
- **Primary model:** Mid tier for daily and weekly briefs, meeting prep, contextual Q&A, and response drafts.
- **Frontier model:** Escalate only ambiguous or complex multi-source requests; baseline assumes 3 of 10 contextual requests per user/month.
- **Routing rule:** Rules first; small model for extraction; mid model for user-facing synthesis; frontier only if confidence is low, sources conflict, or the request requires multi-step reasoning. Do not send every message or meeting through the frontier model.
- **Expected cascade ratio:** About 3 frontier calls per user/month in the baseline. They are ~3.3% of modeled input tokens; keep the frontier share below 5% of total tokens unless usage evidence shows a quality need.

## Pricing Model

**Current pricing:**
$2.35 per user per month

**Proposed AI pricing:**
$9.35 per user month

**Model:** seat-based / usage-based / outcome-based / hybrid

seat based

Pricing Strategy Block, Module 3

Pricing Strategy
- Strategy posture: Maximize
- Pricing model: Seat / Access
- Unit of work metered: number of briefs generated
- Base fee ($/month): 9.35
- Price per unit: $0.43
- Estimated units/user/month: 22
- Implied revenue/user/month: $18.81

Decision Note
Why this pricing structure fits the buyer and the value delivered: A **per-seat base fee with included Workday Briefs and meeting prep** fits knowledge workers because it gives them predictable monthly pricing for daily coordination. An optional per-unit charge can cover unusually high usage while tying extra spend to work delivered. The product’s value is measured in clearer priorities, better-prepared meetings, and faster follow-through—not raw AI tokens.

## Stress Tests

| Scenario | Impact on Margins | Response |
|---|---:|---|
| Base usage | $1.87 / user / month | Pilot and measure actual input/output tokens by feature |
| Inference volume or rates 3× | ~$3.71 / user / month | Enforce context limits, reuse event extraction, cache repeated context where safe, and cap frontier routing |
| Contextual-assistant segment doubles | ~$2.31 / user / month | Add per-seat usage visibility and define a generous included allowance |
| Provider token prices rise 50% | ~$2.33 / user / month | Keep routing provider-neutral and re-benchmark small/mid alternatives |


## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):**
**After (AI-enabled):**
**Net margin shift:**
