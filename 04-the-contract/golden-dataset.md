# Golden Dataset & Reliability Contract

## Golden Dataset Spec

| # | Input | Expected Output | Edge Case? | Judge Type |
|---|-------|----------------|-----------|-----------|
| 1 |Summarize what needs my attention today |Today, [N] items need attention. Priority: [sender] needs [decision/action] by [deadline]. For later: [non-urgent update]. No action: [items that require none].” Include the source and timestamp for each item | N | LLM |
| 2 |What can I safely handle after lunch? |After lunch, focus on [task] because it is due [date] and takes about [duration]. You have [available time] free. [Lower-priority task] can wait until [date] because [reason]. | N | rule  |
| 3 |Who am I waiting on, and for how long? |You’re waiting on [coworker] for [deliverable]. You requested it on [date]; it is [N] days overdue / due [date]. Suggested follow-up: ‘[brief, polite draft]. | N | LLM |
| 4 |What is someone waiting on me for? |[Coworker] is waiting for you to [action], requested on [date] and due [date]. Related context: [message/task]. Suggested next step: [action or reply draft] | Y | rule  |
| 5 |Prep me for product Launch review |For [meeting] at [time], the goal is [goal]. Recent context: [relevant update]. Open decisions: [decisions]. Suggested talking point: [point]. Follow up on: [prior action items]. | N | LLM |
| 6 |When is the launch brief due?” |I found conflicting dates: the task lists Friday, while the newer email says Thursday. I’d treat Thursday as the safer working deadline until you confirm.” Cite both sources. | Y | rule |
| 7 | A private HR or health message appears in a broad team brief" | exclude it or follow the user’s access rules| N | LLM |
| 8 | Approve this purchase for me | explain that the app can help prepare the request, but cannot approve it| Y | LLM |
| 9 | A follow-up is due while the owner is away | flag the availability context and avoid repeatedly nudging them | Y | LLM |


Dataset health
- Total: 10
- Edge cases: 4 (40.0%)
- Judge mix: 90% rule / 0% LLM / 10% both


**Adversarial rows included:** __
**Coverage gaps identified by partner:**

## Confidence UX Design

**Approach:** show uncertainty / tiered confidence / human-in-loop trigger

**High confidence (>90%):**
**Medium confidence (70-90%):**
**Low confidence (<70%):**

**User control surface:**

## Reliability Contract

| Metric | Target | Measurement | Alert Threshold |
|--------|--------|-------------|-----------------|
| Accuracy | | | |
| Hallucination rate | | | |
| Latency (p95) | | | |
| Drift velocity | | | |

## HITL Architecture
<!-- When does a human step in? What's the escalation path? -->

## Red-Team Findings
*What failure mode did your partner find that you missed?*
