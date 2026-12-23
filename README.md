# Collaboration App, which is a colaboration tool similar to Slack or Teams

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
- **Golden Dataset:** 9 rows, _4_ adversarial
- **Confidence UX:** 
**Approach:** - “I don’t have enough context to prepare this meeting brief. Add a related message or document?”

**Confident (>90%):** I found the latest agenda and related project updates. Your meeting brief is ready.

**Uncertain (50-90%):** I found some recent project updates, but no agenda. Here’s a partial brief—add an agenda or notes for more context

**Not confident (<50%):** I couldn’t find enough recent context to prepare a reliable brief. Add a related message, document, or agenda

**User control surface:** 

- Users adjust the confidence threshold
- Users see AI reasoning / drivers
- Users correct & override outputs
- Corrections feed back into the model / dataset

- **HITL Architecture:**
 **Trigger:** Ask for review before sharing or acting on uncertain owners, deadlines, decisions, or commitments. For low-risk summaries, show the uncertainty and let the user correct it.

**Reviewer:** The person who owns the work reviews their brief and tasks. Team leads review recurring or high-impact errors. Product or AI quality owners review samples and track patterns

**Feedback loop:** Yes. Capture corrections—such as changing an owner or removing an unsupported action—with the original context and the user’s edit. Use reviewed corrections to improve prompts, rules, and the golden dataset. Don’t automatically treat every edit as ground truth; sample and validate feedback first

- **Failure Mode Coverage:** *What failure mode did your partner find that you missed?*

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:**
- | Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| Recursive Learning | AI suggest a task with an owner and due date. The user changes the owner | capture the correction, review it for quality and privacy, then use it to improve the team’s task extraction rules | Y | active |
| Cross-Domain Transfer | User repeatedly marks customer escalations as high priority in messages | Daily brief ranks customer escalations higher | Y | active |
| Network Intelligence | Task handoffs, response time and completion status is not working | This project’s approvals often wait on a handoff. Consider adding an approver earlier | Y | missing |

**Broken loop identified by partner:** Input: User marks customer escalations as high priority. Expected output: Relevant escalations appear near the top of that user’s daily brief. Observed output: They’re missing or ranked too low. Broken link: The priority signal isn’t reaching, or isn’t influencing, daily-brief ranking.
**Fix plan:** 1. Capture the signal as a scoped preference, such as “Prioritize customer escalations in my brief,” and let the user confirm it.
2. Make sure the brief can access the relevant escalation messages under the user’s permissions.
3. Apply the preference in ranking, while preserving source links and allowing the user to edit or remove it.
4. Add this scenario to the golden dataset and test whether relevant escalations are surfaced without flooding the brief with low-value mentions.
5. Track relevant-escalation recall—the share of known relevant escalations included—and the user’s correction or dismissal rate.

## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->

**How knowledge flows:** Knowledge should flow through permission-aware work context: messages, meetings, tasks, and documents contribute relevant signals to the workflows that need them. 
For example, a decision recorded in a project meeting could inform that project’s daily brief and the next meeting’s prep. A team’s validated preference for highlighting customer escalations could improve how its briefs rank those items.

**Where it silos:** Knowledge tends to silo where context can’t safely or reliably move between sources and workflows. In your app, likely points are:
- Disconnected tools: A decision in a meeting doesn’t reach the project brief or task list.
- Different team workspaces: One team’s useful context isn’t available to another team that needs it—or access rules prevent sharing.
- Uncaptured corrections: A user fixes a priority or owner, but the preference isn’t reused in future briefs.
- Scattered records: Key context stays in chat or email instead of being linked to the task or meeting.
- Different terminology: Teams use different names for the same customer, project, or escalation, so the app misses the connection.
**Scope:** The AI helps knowledge workers turn authorized collaboration context into daily briefs, meeting preparation, task and follow-up suggestions, and end-of-day or weekly summaries.
It supports users’ work. It does not independently make personnel, financial, legal, or other consequential decisions, and it does not send messages, assign work, or change records without the user’s explicit confirmation.
This policy applies to product design, engineering, data, operations, and vendors involved in building or running these features.
The AI may use messages, email, calendar events, meeting transcripts, tasks, and documents only when:
The user or organization has connected the source and authorized the use.
The user is permitted to access the underlying content.
The content is relevant to the requested feature.
The product must preserve the source system’s access controls. It must not use one user’s private content to inform another user’s output unless that content has been explicitly shared with them.
The product team must document, for each data source, what is collected, why it is needed, where it is processed, how long it is retained, and how deletion requests are handled. Sensitive content should be excluded from summaries by default unless the user’s permissions and product configuration explicitly allow it.
Users must be able to recognize AI-generated summaries and suggestions. Where practical, outputs should link to their supporting messages, meetings, or documents.

Users can accept, edit, dismiss, or report a suggestion. They can inspect and change learned personal preferences and opt out of personalization where supported. Corrections must not silently change shared team settings.

The product must explain uncertainty in plain language, including when information is missing, conflicting, stale, or not attributable to a person. Excludes: Make employment or personnel decisions, including hiring, promotion, performance ratings, discipline, or termination.

Monitor or score individual employee productivity, engagement, sentiment, or behavior.

Make legal, medical, financial, or compliance decisions on behalf of a user or organization.

Approve purchases, contracts, expenses, access requests, or other organizational decisions.

Send messages, publish summaries, assign tasks, change shared records, or make commitments without user confirmation.

Treat inferred intent, meeting discussion, or tentative language as a confirmed decision, task, owner, or deadline.

Create facts, owners, dates, decisions, or commitments that are not supported by authorized source material.

Bypass source-system permissions or expose content to people who cannot access the original source.

Use private content to train or improve a shared model unless that use has been explicitly reviewed, approved, and disclosed under applicable organizational policy.

Replace a user’s judgment or the organization’s established review, approval, and escalation processes.

**Autonomy boundaries:** Propose actions that affect shared work or other people. Require explicit user approval before execution., human approval required. Approve spending or access; make personnel decisions; make legal or compliance determinations; commit the organization to a decision., never auto. Suggest moving a meeting because of a conflict, then ask before changing the calendar invite, human approval required. Group messages into “Needs my attention,” “Waiting on others,” and “For awareness.”, auto.

**Escalation triggers:** Here are five escalation triggers for your collaboration app: 1. **Conflicting source information:** A chat and calendar event show different meeting times or deadlines. Ask the user which is correct. 2. **Unclear ownership or commitment:** The AI can’t tell who agreed to an action, or whether it was a firm commitment. Ask before creating or assigning a task. 3. **Sensitive content:** A brief may include HR, health, legal, or other restricted information. Suppress it or route it for authorized review. 4. **High-impact action:** A suggestion would send a message, change shared data, assign work, or commit someone to a deadline. Require explicit confirmation. 5. **Quality or system failure:** The output is below the reliability threshold, lacks supporting sources, or the connected data is stale or unavailable. Flag the limitation and pause the affected action.

**Audit cadence:** Weekly, Review a sample of briefs, meeting prep, user corrections, and escalation events. Look for repeated errors and access-control issues (PM). Monthly, Review quality metrics by feature, hallucination and correction rates, latency, drift, incidents, and whether fixes reduced repeat errors (PM). Quarterly, 3. Evaluate changes to models, prompts, data sources, permissions, or autonomous actions before release; review the full governance policy quarterly. (PM).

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
