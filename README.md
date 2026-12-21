# Webex App, which is a colaboration tool similar to Slack or Teams

> Knowledge workers can turn fragmented messages, tasks, and meetings into focused progress with an AI collaborator that organizes context, prepares them for conversations, and keeps work moving.**

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [x] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** Webex App, which is a colaboration tool similar to Slack or Teams
- **AI Value Archetype:** Creator
- **Vulnerability Scores:** _(add: Moat _/5 · Data _/5 · Platform _/5)_
- **Top Risk:** A competitor’s standout collaboration or AI feature could make Webex’s core workflows feel replaceable and weaken its hold on users.
- **Confidence:** M
- **Prototype:** [Open the interactive prototype](https://sanjsinh.github.io/my-ai-product-strategy/01-the-bet/prototype.html)
- **Kill Criteria:** Kill the bet if, after a pilot, knowledge workers don’t regularly use the daily brief and meeting prep, or if these features fail to measurably improve task completion and follow-through.**

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:** _15_/20
- **Weakest Loop:** Domain Context Loop, Network Loop (3/5) **Fix for weakest loop:** Stress test
- **Top Encroachment Threat:** Microsoft Teams **Vector:** Meeting summaries and Task suggestions
- **Encroachment Defense:** My best defense is to prove that the product improves cross-workflow follow-through: it reliably connects messages, meetings, and tasks, shows what needs attention, and helps users close commitments.
- **Vendor Portability:** _(add: Ready / Partial / Locked)_ Ready

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):** 75%
- **Gross Margin (AI-adjusted):**  80%
- **Pricing Model:** seat-based
- **Pricing Today → Tomorrow:** $2.35 per user per month → $9.35 per user month
- **Total AI COGS / unit:** $1.87
- **Cascading Strategy:**  **Triage model:** Small tier for message/email classification, urgency, task extraction, due dates, and follow-up matching.
- **Primary model:** Mid tier for daily and weekly briefs, meeting prep, contextual Q&A, and response drafts.
- **Frontier model:** Escalate only ambiguous or complex multi-source requests; baseline assumes 3 of 10 contextual requests per user/month.
- **Routing rule:** Rules first; small model for extraction; mid model for user-facing synthesis; frontier only if confidence is low, sources conflict, or the request requires multi-step reasoning. Do not send every message or meeting through the frontier model.
- **Expected cascade ratio:** About 3 frontier calls per user/month in the baseline. They are ~3.3% of modeled input tokens; keep the frontier share below 5% of total tokens unless usage evidence shows a quality need
- **Net Margin Shift:** 75% -> 80%
- **Break-even at:** 

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:**
- **Golden Dataset:** 7 rows, __ adversarial
- **Confidence UX:** show uncertainty / tiered confidence / human-in-loop trigger
- **HITL Architecture:**
- **Failure Mode Coverage:** *What failure mode did your partner find that you missed?*

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:** | Loop | Input | Output | Compounds? | Status | |------|-------|--------|-----------|--------| | | | | Y/N | active / broken / missing | | | | | Y/N | active / broken / missing | | | | | Y/N | active / broken / missing |
- **Governance Posture:** **Autonomy boundaries:**
- **Autonomy Boundaries:** **Escalation triggers:**
- **Escalation Triggers:** **Audit cadence:**
- **Audit Cadence:** **Regulatory exposure (EU AI Act / other):**
- **Shadow AI Audit (user-side):** __ workarounds found · **Estimated hidden spend:** build candidates
- **Agent Boundaries:**
- **Regulatory Exposure:**

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now):**
- **Horizon 2 (Next):**
- **Horizon 3 (Bet):**
- **Board Narrative:** **The case:**
- **Ask:** ## M1 Baseline vs. Now
- **Key Strategic Change:**

→ Details: [`06-the-pitch/`](06-the-pitch/)
