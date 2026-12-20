# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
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

## Governance Policy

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


**Regulatory exposure (EU AI Act / other):**

## Agent Topology
<!-- If using agents: what can each agent do? What can't it do? Who approves what? -->

## Shadow AI Audit

| Tool | Owner | Risk Level | Decision |
|------|-------|-----------|----------|
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |

**Total tools found:**
**Tools after triage:**
**Estimated hidden spend:**
