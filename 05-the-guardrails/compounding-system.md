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


**Scope:**
**Autonomy boundaries:**
**Escalation triggers:**
**Audit cadence:**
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
