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

**Approach:** - “I don’t have enough context to prepare this meeting brief. Add a related message or document?”

**Confident (>90%):** I found the latest agenda and related project updates. Your meeting brief is ready.

**Uncertain (50-90%):** I found some recent project updates, but no agenda. Here’s a partial brief—add an agenda or notes for more context

**Not confident (<50%):** I couldn’t find enough recent context to prepare a reliable brief. Add a related message, document, or agenda

**User control surface:** 

- Users adjust the confidence threshold
- Users see AI reasoning / drivers
- Users correct & override outputs
- Corrections feed back into the model / dataset

## Reliability Contract

| Metric | Target | Measurement | Alert Threshold |
|--------|--------|-------------|-----------------|
| Accuracy | 92 | - Meeting prep: relevant context found, factual claims supported by sources, and important context missed.
- Task extraction: correct action, owner, and due date—measured separately.
- Daily brief: important items included, irrelevant items surfaced, and priority ordering judged useful.
- Uncertainty handling: whether the AI flags missing or conflicting context instead of guessing.
- User impact: correction rate and time saved, to check whether quality translates into value. | 88 |
| Hallucination rate | < 2% | For each claim in a meeting brief or daily summary, check it against the source messages, emails, calendar entries, or transcript. Mark it supported, unsupported, or unclear. Count unsupported claims in the rate; track unclear claims separately so they don’t hide uncertainty. | > 5% |
| Latency (p95) | < 5 sec | - Daily brief: p95 under 10 seconds
- Meeting prep: p95 under 8 seconds
- Quick follow-up or task extraction: p95 under 3 seconds | > 10 sec → trigger gold-set audit |
| Drift velocity | < 2% | if meeting-prep quality moves from 92% to 89% in four weeks | > 4% → auto-rollback to last good model |

## HITL Architecture

**Trigger:** Ask for review before sharing or acting on uncertain owners, deadlines, decisions, or commitments. For low-risk summaries, show the uncertainty and let the user correct it.

**Reviewer:** The person who owns the work reviews their brief and tasks. Team leads review recurring or high-impact errors. Product or AI quality owners review samples and track patterns

**Feedback loop:** Yes. Capture corrections—such as changing an owner or removing an unsupported action—with the original context and the user’s edit. Use reviewed corrections to improve prompts, rules, and the golden dataset. Don’t automatically treat every edit as ground truth; sample and validate feedback first

## Red-Team Findings
*What failure mode did your partner find that you missed?*
