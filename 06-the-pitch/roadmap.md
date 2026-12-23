# Executive Strategy Evaluation: Next Gen Collaboration App AI Strategy

**Board-level assessment: Promising product direction, but not yet an
investment-ready strategy.**

The strategy has a credible product thesis: move Webex beyond meeting
summaries and AI-generated content toward an intelligent collaboration
assistant that connects messages, meetings, decisions, and tasks, and
helps employees follow through on commitments.

That is a meaningful differentiation opportunity. However, the strategy
currently describes a reasonably thoughtful AI feature architecture more
clearly than it establishes a compelling business investment case.

Three issues stand out:

1.  **Differentiation:** Microsoft Teams and other collaboration
    platforms can replicate daily briefs, meeting preparation, task
    extraction, and contextual summaries.
2.  **Business case:** The proposed pricing increase and margin
    improvement are not yet supported by customer willingness-to-pay
    evidence or sufficiently transparent unit economics.
3.  **Validation:** The strategy lacks a sufficiently mature validation
    framework, measurable reliability targets, and a clear path from
    pilot adoption to business impact.

## 1. Bet Validation --- Score: 3/5

**Strengths** - The product direction addresses a genuine workplace
problem: information fragmentation across messages, meetings, and
tasks. - The focus on daily briefs, meeting preparation, and
follow-through creates a coherent user experience rather than a
collection of disconnected AI features. - The kill criteria are
directionally good. They focus on recurring usage and measurable
improvements in task completion. - Medium confidence is appropriate
given the competitive and adoption uncertainty.

**Gaps** - There is no evidence of customer interviews, user research,
workflow observation, or pilot data supporting the hypothesis. - The
strategy doesn't identify the primary target persona. Is this designed
for knowledge workers, managers, executives, project leaders, or
customer-facing employees? - Daily brief and meeting preparation are
features, not necessarily the problem customers are willing to pay to
solve. - The kill criteria are qualitative. "Regularly use" and
"measurably improve" need numerical thresholds. - The prototype
demonstrates a concept but does not validate demand or willingness to
pay.

**Recommendation**

Establish a 6-week validation program with 30--50 knowledge workers
across different customer segments.

Test this falsifiable hypothesis:

> Webex AI users will save at least 15 minutes per working day and
> improve follow-through on commitments by at least 20%, resulting in
> sustained weekly usage and measurable willingness to pay.

Suggested validation metrics: - 60%+ weekly active adoption among pilot
participants. - 40%+ daily brief engagement. - 20% improvement in
identified commitment follow-through. - 15 minutes or more of
self-reported time saved daily. - Positive willingness-to-pay feedback
from economic buyers.

Define the decision to continue, pivot, or kill before starting the
pilot.

## 2. Capability Assessment --- Score: 3.5/5

**Strengths** - The cascading model architecture is sensible. Rules and
smaller models handle extraction, mid-tier models perform synthesis, and
frontier models are reserved for complex cases. - The strategy
recognizes that AI value depends on connecting information across
workflows, not simply generating content. - Vendor portability is
identified as Ready, which is strategically important. - The
correction-feedback mechanism is thoughtfully designed, including
validation rather than blindly treating user edits as ground truth.

**Gaps** - The strategy does not distinguish existing Webex capabilities
from capabilities that must be built. - Cross-workflow data access is a
substantial engineering challenge. Messages, meeting transcripts,
recordings, tasks, calendars, and documents may have different
permissions and availability. - Entity resolution is missing. The system
must reliably recognize that a person, project, decision, or commitment
mentioned in different conversations refers to the same underlying
context. - There is no explicit capability plan for retrieval, ranking,
context assembly, temporal reasoning, and source attribution. - Vendor
portability does not necessarily mean architectural portability.
Model-specific prompts, embeddings, evaluation pipelines, and latency
characteristics can create hidden dependencies.

**Recommendation**

Create a capability maturity matrix:

  Capability                                    Priority
  --------------------------------------------- ----------
  Unified collaboration context and retrieval   Critical
  Identity, project and commitment resolution   Critical
  AI ranking and personalization                Critical
  Model routing and orchestration               High
  Feedback and evaluation pipelines             High
  Cross-platform integrations                   Medium

Establish a technical architecture and delivery roadmap that explicitly
identifies reuse of existing Webex infrastructure versus net-new
investment.

The critical capability to get right is the **context layer**. Without
reliable context, even the best foundation model will produce mediocre
results.

## 3. Impact Analysis --- Score: 2.5/5

**Strengths** - The strategy identifies productivity improvement and
task follow-through as the underlying value proposition. -
Cross-workflow intelligence has the potential to increase user
engagement and make Webex more central to daily work. - There is
potential for both monetization and retention improvement. - The
compounding loops could create increasing value as more user
interactions and corrections become available.

**Gaps** - There is no quantified business impact model. - The strategy
doesn't connect productivity improvements to Webex business outcomes
such as paid seat expansion, premium AI attach rate, customer retention,
competitive displacement prevention, and average revenue per user. - The
opportunity cost is not discussed. Webex could alternatively invest in
AI meeting intelligence, contact center AI, calling intelligence, or
deeper integrations with enterprise applications. - It is unclear
whether the product creates incremental value or simply adds
capabilities customers already receive through Microsoft 365 Copilot or
other AI tools. - The strategy doesn't distinguish individual
productivity gains from enterprise-level economic value.

**Recommendation**

Build an impact model that connects product usage to commercial
outcomes.

Prioritize three business metrics: 1. **AI monetization:** Percentage of
eligible Webex customers purchasing the AI premium tier. 2.
**Retention:** Improvement in renewal and retention rates among
customers adopting the AI capabilities. 3. **Engagement:** Increase in
weekly active Webex users and cross-workflow engagement.

Model three scenarios:

  Scenario         AI attach rate Business outcome
  -------------- ---------------- -----------------------------------
  Conservative                 5% Limited incremental monetization
  Base                        15% Meaningful premium revenue
  Aggressive                  30% Significant expansion opportunity

These are planning assumptions, not forecasts. Validate them against
customer research and actual conversion data.

The board-level question should be:

> Does this make Webex more valuable to existing customers, or does it
> create a reason for customers to choose Webex over Teams?

The distinction is fundamental.

## 4. Defensibility Check --- Score: 2.5/5

**Strengths** - The strategy correctly identifies Microsoft Teams as the
primary competitive threat. - It recognizes that connecting messages,
meetings, and tasks is more defensible than simply generating meeting
summaries. - The data flywheel score of 15/20 suggests a reasonably
developed understanding of how user feedback and workflow interactions
can improve the product. - The proposed feedback mechanisms could create
personalized experiences over time.

**Gaps** - The current moat is not sufficiently differentiated. -
Microsoft has access to Teams conversations, Outlook, SharePoint,
OneDrive, Planner, and other Microsoft 365 services. This creates a
significant advantage in cross-workflow context. - OpenAI and other AI
providers can increasingly offer similar contextual assistance. - A
15/20 flywheel score is not evidence of defensibility. The actual loops
need demonstrated improvements in product quality. - Network effects are
weak or unproven. Individual corrections do not automatically create
team-level intelligence. - Switching costs are currently low. Users can
move to another collaboration platform without losing a unique, deeply
embedded workflow.

**Recommendation**

Shift the moat strategy from **AI-generated productivity to enterprise
workflow intelligence**.

Build differentiated capabilities around: - Understanding commitments
across conversations and meetings. - Tracking ownership and
accountability across teams. - Identifying dependencies and stalled
decisions. - Proactively identifying missed handoffs. - Connecting
decisions to subsequent execution.

For example, a project manager should not simply receive a meeting
summary. Webex should identify that a commitment made in Monday's
meeting remains unresolved, that the responsible person has not
responded to a related message, and that the delay could affect a
project milestone.

This is much more valuable than another meeting summary.

The strategic objective should be to become the **system of intelligence
for enterprise collaboration**, rather than another AI assistant
embedded in a collaboration application.

## 5. Pricing Alignment --- Score: 2.5/5

**Strengths** - Seat-based pricing is consistent with the Webex
enterprise licensing model and relatively easy for enterprise customers
to understand. - The proposed cascade architecture demonstrates
awareness of inference economics. - Limiting frontier-model usage to
approximately 3 calls per user per month is a sensible cost-control
mechanism. - The proposed price increase from \$2.35 to \$9.35 per user
per month represents a meaningful monetization opportunity if customers
perceive sufficient incremental value.

**Gaps** - The pricing assumptions are not backed by willingness-to-pay
evidence. - There is an important inconsistency in the financial model.

The strategy states: - Current gross margin: 75%. - AI-adjusted gross
margin: 80%. - AI COGS: \$1.87 per user. - Price: \$9.35 per user per
month.

If \$9.35 is the selling price and \$1.87 is the incremental AI COGS, AI
costs alone represent 20% of revenue. That leaves 80% contribution
margin before other relevant costs, but it does not establish an 80%
overall gross margin.

The current and future margin calculations need a common cost and
revenue baseline.

Additional gaps: - The break-even calculation is missing. - There is no
analysis of power users consuming 10x average inference volume. - A
2--3x increase in inference costs could materially affect margins. - It
is unclear whether the \$9.35 price is incremental AI pricing or the
total price of the offering. - Seat-based pricing may not align with the
value delivered to different user segments.

**Recommendation**

Develop a three-tier commercial model:

  -----------------------------------------------------------------------
  Tier                    Positioning             Pricing approach
  ----------------------- ----------------------- -----------------------
  Essential AI            Basic summaries and     Included or low-cost
                          content assistance      add-on

  AI Productivity         Daily briefs, meeting   Premium per-seat
                          preparation, contextual subscription
                          Q&A                     

  AI Intelligence         Cross-workflow          Premium enterprise tier
                          commitments, proactive  
                          insights and enterprise 
                          intelligence            
  -----------------------------------------------------------------------

Additionally, model unit economics under three usage conditions: -
Average user. - Power user (5x--10x average usage). - High-complexity
enterprise user.

Stress-test inference costs at 2x and 3x current assumptions.

**Important:** Establish willingness to pay through actual customer
pricing conversations and paid pilots, not simply survey responses about
feature attractiveness.

## 6. Trust & Reliability --- Score: 3/5

**Strengths** - The confidence-based UX is a good design decision. - The
distinction between high-confidence, partially supported, and
insufficient-context responses is appropriate. - The human-in-the-loop
approach is particularly relevant for assigning owners, deadlines, and
commitments. - The strategy recognizes that user corrections must be
reviewed before being used as training or evaluation signals. -
Preserving user control and allowing corrections are important
enterprise adoption requirements.

**Gaps** - A golden dataset with only 9 rows, including 4 adversarial
examples, is insufficient for evaluating a product operating across
multiple enterprise workflows. - There is no explicit reliability
target. - Confidence thresholds of 90% and 50% are not meaningful unless
the model's confidence is calibrated against actual correctness. - The
strategy does not define how unsupported claims, missing context, stale
information, or conflicting sources are handled. - "AI
reasoning/drivers" needs clarification. Users should see evidence and
source attribution, not necessarily internal model reasoning. - There
are no latency or availability targets. - There is no explicit privacy
or permission-boundary validation for information retrieved across
messages, meetings, and documents.

**Recommendation**

Establish an enterprise AI reliability framework.

Proposed initial pilot targets:

  Metric                                            Proposed target
  ------------------------------------------ ----------------------
  Factual accuracy of surfaced information                     ≥95%
  Correct attribution of owners                                ≥95%
  Correct commitment/deadline extraction                       ≥90%
  Source traceability                                          100%
  Unauthorized information disclosure                             0
  Daily brief generation latency               P95 under 10 seconds
  Service availability                                       ≥99.9%

These are proposed targets, not measured performance. They should be
validated against representative customer data.

Expand the golden dataset to at least 200--500 carefully annotated cases
covering: - Missing information. - Conflicting information. - Incorrect
owner attribution. - Outdated information. - Cross-team permission
restrictions. - Ambiguous commitments. - Incorrect priority ranking. -
Adversarial or misleading messages.

Most importantly, introduce a **trust-before-action principle**: AI can
recommend and summarize autonomously, but must obtain appropriate
confirmation before executing consequential actions.

## 7. Governance & Scale --- Score: 3/5

**Strengths** - The strategy has identified three compounding
mechanisms: recursive learning, cross-domain transfer, and network
intelligence. - The broken customer-escalation prioritization loop is a
useful example of diagnosing an actual product weakness. - The fix plan
is actionable and includes measurable recall and dismissal metrics. -
The strategy appropriately recognizes permission boundaries and the need
for user confirmation. - Validating corrections before incorporating
them into product improvements is a strong governance practice.

**Gaps** - The network intelligence loop is explicitly marked missing,
yet the strategy still assumes that the system can generate team-level
insights. - There is no formal model governance framework covering model
changes, versioning, evaluation, rollback, and monitoring. - Data
retention, customer data isolation, regional data residency, and
auditability are not sufficiently addressed. - The strategy does not
explain how feedback from one user will be prevented from
inappropriately influencing another user's experience. - There is no
clear approach to detecting performance degradation after model or
prompt changes. - The user-side shadow AI audit is missing. Employees
may already be using Microsoft Copilot, ChatGPT, or internal agents to
solve the same problems. - There is no explicit 10x scale assessment
covering infrastructure, retrieval throughput, indexing, concurrency,
and support costs.

**Recommendation**

Establish an AI governance and operational framework with five pillars:

1.  **Data governance:** Permissions, retention, isolation, residency,
    and audit trails.
2.  **Model governance:** Version control, evaluation gates, rollback,
    and provider portability.
3.  **Quality monitoring:** Continuous evaluation of accuracy,
    hallucination, relevance, and ranking.
4.  **Feedback governance:** Validated corrections, scoped
    personalization, and protection against feedback contamination.
5.  **Enterprise control:** Admin policies, AI usage visibility, and
    configurable autonomy levels.

Also run a shadow AI audit with 10--15 enterprise customers.

Understand: - Which collaboration workflows employees are already
solving with external AI. - Which data they are exporting from Webex. -
Which AI agents they have built independently. - Which workflows they
consider sufficiently valuable to pay for. - What prevents them from
using Webex AI for those workflows.

This could uncover a more important product opportunity than adding
another AI feature.

## 8. Gap Identification --- Score: 2.5/5

**Strengths** - All five strategic components are represented. - The
strategy considers product value, defensibility, economics, reliability,
and governance rather than focusing exclusively on AI capabilities. -
The identified competitive threat is realistic. - The broken feedback
loop demonstrates a willingness to identify execution weaknesses rather
than simply present a positive strategy narrative.

**Gaps** - The Bet is missing evidence of customer demand. - The Moat
has a compelling direction but no proven competitive advantage. - The
Margin has incomplete financial calculations and no break-even
analysis. - The Contract has no explicit reliability promise. - The
Guardrails have a missing network intelligence loop and incomplete
enterprise governance. - The vulnerability scores (Moat, Data, Platform)
have not been populated. - The weakest-loop fix is described as "Stress
test" but does not specify what is being tested, how, or what success
looks like. - The strategy does not establish a clear product boundary:
Is Webex building a personal productivity assistant, a team
collaboration intelligence platform, or an enterprise agentic workflow
platform?

**Recommendation**

Make one strategic choice before expanding the feature roadmap:

> Position Webex AI as an Enterprise Collaboration Intelligence
> Platform, not simply an AI productivity assistant.

This creates a stronger strategic narrative:

  -----------------------------------------------------------------------
  Strategic layer                     Desired outcome
  ----------------------------------- -----------------------------------
  Personal intelligence               Understand what matters to each
                                      employee

  Collaboration intelligence          Connect conversations, meetings and
                                      decisions

  Execution intelligence              Track commitments, owners and
                                      dependencies

  Enterprise intelligence             Identify organizational bottlenecks
                                      and missed handoffs
  -----------------------------------------------------------------------

This positioning also creates a natural progression from individual
productivity to team-level and enterprise-level value.

The most important unanswered board question is:

> Why should a customer buy Webex AI when Microsoft already has access
> to the same collaboration information through Teams and Microsoft 365?

The answer cannot simply be that Webex will provide better summaries or
more intelligent task suggestions.

It must demonstrate a differentiated outcome that customers cannot
easily achieve through their existing collaboration stack.

------------------------------------------------------------------------

# Final Board Assessment

## Overall Strategy Strength: 2.9/5

**Assessment: Promising, but requires validation.**

The strategy has a good product thesis and thoughtful AI architecture,
but lacks sufficient evidence of customer demand, defensibility, and
commercial viability to justify large-scale investment.

  Dimension                 Score
  ----------------------- -------
  Bet Validation              3.0
  Capability Assessment       3.5
  Impact Analysis             2.5
  Defensibility               2.5
  Pricing Alignment           2.5
  Trust & Reliability         3.0
  Governance & Scale          3.0
  Gap Identification          2.5

*Scores are strategic assessments based on the information provided, not
measured product performance.*

## Biggest Risk

**Webex builds a good AI assistant, but Microsoft Teams makes the same
capabilities available natively, leaving Webex with insufficient
differentiation to justify a premium price.**

This is more than a feature competition problem.

Microsoft has a structural advantage because it connects collaboration,
productivity applications, enterprise identity, and organizational data.

If Webex's AI experience is primarily: - Meeting summaries. - Daily
briefs. - Task extraction. - Contextual Q&A. - Suggested responses.

Then Microsoft can potentially replicate the experience without
requiring customers to adopt another AI product.

The real opportunity is to move beyond information summarization toward
**proactive enterprise execution intelligence**.

For example, Webex should be able to identify: - Commitments that are
not being fulfilled. - Decisions that have not translated into action. -
Dependencies blocking project progress. - Customer escalations that are
not receiving attention. - Organizational handoffs that are falling
through the cracks.

That is a much stronger strategic proposition.

## Top 3 Actions to Take Next

### 1. Validate the differentiated value proposition

Run customer pilots and competitive assessments against Microsoft 365
Copilot.

Measure whether Webex delivers better cross-workflow follow-through, not
simply whether users like its AI features.

**Deliverable:** Validated customer problem, target persona, usage
evidence, and differentiation hypothesis.

### 2. Build the enterprise context and intelligence layer

Prioritize unified context retrieval, identity resolution, commitment
tracking, workflow relationships, and enterprise permissions.

Treat this as the foundational product capability rather than building
more standalone AI features.

**Deliverable:** Architecture and phased roadmap for personal, team, and
enterprise intelligence.

### 3. Prove monetization and unit economics

Validate the proposed \$9.35 price point, establish a complete
AI-adjusted gross margin model, and test power-user consumption.

Connect premium AI adoption to incremental revenue, retention, and
customer expansion.

**Deliverable:** Three-year business case with conservative, base, and
aggressive scenarios.

## Advice as a Board Advisor

I would not kill this strategy. I would, however, challenge the team to
sharpen the strategic ambition before committing significant engineering
resources.

The current strategy is largely about making Webex users more
productive.

The bigger opportunity is making Webex understand how work happens
across an enterprise and proactively help work get completed.

There is an important difference:

  Current ambition             Stronger ambition
  ---------------------------- -----------------------------------
  Summarize meetings           Understand decisions
  Generate tasks               Track commitments
  Prepare daily briefs         Identify what needs attention
  Suggest responses            Drive follow-through
  Provide contextual answers   Understand organizational context

**Suggested strategic north star:**

> Transform Webex from a collaboration application into an intelligent
> enterprise work platform that understands conversations, decisions,
> commitments, and dependencies---and proactively helps organizations
> get work done.

That is a more ambitious product vision, a stronger differentiation
story, and potentially a more compelling monetization opportunity.

**Final verdict:** The strategy deserves investment in a focused
validation phase. It does not yet justify full-scale investment based on
the evidence presented.

# Three-Horizon Roadmap & Board Pitch

## Roadmap

### Horizon 1, Ship (0–4 weeks)

| Initiative | Strategy Component | Why it ships now | Confidence |
|---|---|---|---|
| Define event instrumentation | Bet | Establishes baseline and tracks whether the core brief and prep workflows improve follow-through. | H |
| Lock pilot scope | Bet | Keeps the first release focused on the workflows named in the bet. | H |
| Select pilot teams and measure baseline | Bet | Creates a Webex-heavy cohort and a before-state for pilot evaluation. | H |
| Connect authorized read-only sources | Guardrails | Access enforcement and source links are prerequisites for trustworthy cross-workflow context. | M |
| Build personalized My Day screen | Bet | Makes the core collaboration workflow visible in one place. | H |
| Build prioritized daily brief | Bet | Directly tests regular use of messages and email organized by priority. | H |
| Separate attention from urgent work | Bet | Helps users handle important, non-critical work without blurring urgency. | H |
| Expand golden and adversarial datasets | Contract | Covers stale context, attribution, dates, and access boundaries before pilot use. | H |
| Implement uncertainty and escalation UX | Contract | Makes uncertainty visible and routes consequential claims for review. | H |

### Horizon 2, Validate (1–3 months)

| Initiative | Strategy Component | Hypothesis | Kill Criteria | Confidence |
|---|---|---|---|---|
| Build meeting and call preparation | Bet | Contextual prep will reduce time spent getting ready for calls and meetings. | If median prep time has not fallen by 20% by the end of the pilot, stop expanding prep features. | M |
| Show both sides of coworker follow-ups | Moat | Connecting messages and tasks will help users close commitments across workflows. | If owner and follow-up direction are wrong in more than 5% of reviewed pilot items, stop and fix attribution before expanding. | M |
| Add AI work acceleration suggestions | Bet | Editable summaries, reply drafts, and action extraction will speed up routine collaboration. | If fewer than 30% of suggestions are used or meaningfully edited by pilot users, stop expanding the suggestion set. | M |
| Build end-of-day wrap and next-day focus | Bet | A concise completed-task count and next-day focus will improve task completion. | If wrap users do not complete more planned tasks than non-users by pilot end, stop extending the recap workflow. | M |
| Run the four-week instrumented pilot | Bet | Regular use of the brief and prep will improve collaboration follow-through. | If fewer than half of pilot users use the brief at least three days per week by week 11, stop the bet. | M |
| Measure action completion against baseline | Bet | Better context and follow-up visibility will raise completion within 48 hours. | If completion does not improve by at least 10 percentage points by week 11, stop scaling follow-up features. | M |
| Measure meeting-prep time against baseline | Bet | Meeting context will reduce median preparation time. | If median prep time is not at least 20% lower by week 11, stop scaling meeting prep. | M |
| Review quality and incidents weekly | Contract | Source support, task correctness, and access checks can meet the reliability bar in real use. | If a critical access or unsupported-commitment incident remains unresolved at week 11, stop expansion. | M |
| Validate the correction loop | Contract | Reviewed corrections will reduce repeated extraction and ranking errors. | If repeated errors do not decline on the fixed evaluation set by week 11, stop using corrections to update preferences. | M |
| Review go, revise, or stop decision | Bet | Pilot results can determine whether the product improves the target workflow enough to continue. | If adoption and follow-through gates are missed at week 12, stop the current bet or rewrite it. | H |
| Validate AI unit economics | Margin | Usage-based cost data will show whether the model cascade supports the margin target. | If observed AI cost cannot support the target margin at pilot usage by week 12, stop scaling the current routing plan. | M |
| Add user-confirmed follow-up actions | Moat | Confirmed actions will help users close commitments while preserving control. | If confirmation does not improve completion without increasing consequential errors by week 12, stop the action feature. | M |
| Productionize integrations and controls | Guardrails | Permission sync, retention, deletion, audit, and rollback controls are required for production use. | If the production-readiness review finds unresolved access or deletion gaps, stop rollout. | M |
| Establish ongoing quality and cost reviews | Guardrails | Regular reviews will catch drift, incidents, and cost changes after launch. | If named owners and review thresholds are not active before rollout, stop production expansion. | M |

### Horizon 3, Explore (3–6 months)

| Initiative | Strategy Component | What must be true first | Confidence |
|---|---|---|---|
| Build weekly summary and archive | Bet | Daily wrap is useful, retained data follows the agreed policy, and users want a weekly view. | L |
| Extend preference learning across workflows | Moat | Corrections are validated, opt-in controls work, and the correction loop improves the initial brief. | L |

### Unmapped (cut or rethink)

| Initiative | Why it’s unmapped | Recommendation |
|---|---|---|
| Validate provider portability | The strategy already marks portability “Ready,” and this initiative has no named fallback or cost, latency, or quality advantage to test. | Rethink as a bounded replacement test with a specific savings or resilience target. |

### Mapping Disagreements

No user mappings were supplied; no mapping disagreements.

**Horizon balance:** H2 is the most crowded; H1 needs clearer build owners and reliability targets to make the core release executable. **H3 bet to protect:** preference learning across workflows, once the correction loop is proven. **Kill today:** the standalone provider portability test until a fallback provider has a measurable advantage.


## Board Pitch

**Thesis (1 sentence):**
Invest three months in proving that Webex can help knowledge workers complete more commitments by connecting the messages, meetings, and tasks they already use.

**The case:**
1. **Why now:** Collaboration suites are already putting AI into everyday meeting and messaging workflows: Microsoft Teams offers AI recaps and action suggestions, while Google Meet can produce notes and suggested next steps. This makes basic summaries easier to match and raises the cost of waiting; the opening is to test whether Webex can win on follow-through across a workday. [Microsoft Teams recap](https://support.microsoft.com/en-us/teams/meetings-events/recap-a-teams-meeting), [Google Meet AI notes](https://workspace.google.com/solutions/ai/ai-note-taking/)
2. **What’s defensible:** The proposed moat is the **cross-workflow follow-through loop** in M2: connect messages, meetings, and tasks, then use reviewed corrections to improve what the brief surfaces. The current 15/20 flywheel score is not yet demonstrated: the network-intelligence loop is marked missing, and the customer-escalation preference is a known broken loop. The near-term proof is whether fixing that loop measurably improves relevance and action completion.
3. **The economics:** **$1.87 AI COGS per user per month** against a proposed $9.35 price implies 80% gross margin only if $1.87 includes all cost of service. The current $2.35 price and 75% margin imply about $0.59 COGS, so the stated 75% → 80% margin improvement does not reconcile without a clarified cost and pricing bridge. If AI COGS alone doubles to $3.74 at $9.35 revenue, gross margin falls to 60% before any other costs. The model cascade limits frontier use to about three calls per user monthly, but actual usage, power-user costs, and willingness to pay still need pilot evidence.

**The risks:**
1. **Trust / failure modes:** The most damaging failure is exposing restricted content or presenting an unsupported owner, date, or commitment as fact. M4 has confidence tiers, source review, and human confirmation for uncertain consequential actions, but the reliability target is blank and the nine-row dataset is too small to establish safety. Expand the adversarial set, measure source support and attribution separately, and pause affected workflows after a serious access or commitment error.
2. **Scale / governance:** At 10× usage, inference cost, permission enforcement, correction review, and monitoring could grow faster than the product’s value. M5 has an identified correction path, but the network loop is not working and governance owners, review thresholds, and production controls are not specified. Keep the pilot read-only except for user-confirmed actions; make permission, retention, audit, and rollback readiness gates for expansion.
3. **Competitive:** Microsoft could bundle good-enough meeting summaries and task suggestions into Teams, removing the reason to try a separate experience. The kill condition should be explicit: if fewer than half of pilot users use the brief at least three days a week, or action completion fails to improve by 10 percentage points after the pilot, stop scaling the current bet; if meeting-prep time does not fall by 20%, stop expanding prep.

**The ask:**
Approve **$250,000, two engineers, and one PM for three months** to instrument and run the pilot, validate the core read-only workflows, and return with adoption, follow-through, trust, and actual cost results. Fund this by pausing the **H3 weekly archive and cross-workflow preference expansion**, plus any broader autonomous action work, until the core loop clears its gates. This is a proposed allocation; the strategy does not identify a specific portfolio initiative that leadership would defer.

## Presenter coaching notes

- **Opening line (literally say this first):** “I’m asking for three months to prove Webex can help teams close more commitments across the work they already do.”
- **If you only get 60 seconds:** Webex should test whether connecting messages, meetings, and tasks improves follow-through, which is harder to defend than summaries alone but more valuable if proven. The biggest risks are weak differentiation and unvalidated economics: the stated 80% margin does not reconcile unless $1.87 includes all costs. I’m asking for $250,000 and a three-person team for three months, with the weekly archive and broader automation paused until the pilot proves repeat use and measurable impact.
- **The one question they’ll ask first:** “Why should we fund this instead of improving Webex’s existing collaboration workflows?” **Answer:** “We should fund it only as a time-boxed test of whether cross-workflow follow-through improves enough to retain users; if the adoption and action-completion gates are missed, we stop rather than broaden the feature set.”


## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:**
**Module 1 framed the product as an AI-powered collaboration experience. The strategy now frames it as a testable bet on improving follow-through across messages, meetings, and tasks.**

The biggest changes are:

- **From features to an outcome:** Daily briefs and meeting prep are now means to help users close commitments, with proposed pilot measures for repeat use, prep time, and task completion.
- **From assumed moat to an unproven loop:** The defense is now the cross-workflow follow-through loop, but the strategy acknowledges that preference learning is broken in an example case and the network-intelligence loop is missing.
- **From AI cost estimate to an economics question:** You’ve added model-tier routing and a $1.87 AI cost estimate, but the stated 80% margin needs reconciliation with pricing and full costs.
- **From generic confidence to governance:** The strategy now includes confidence tiers, human review, correction capture, escalation triggers, and audit cadence ideas. Reliability targets and production controls still need definition.
- **From broad ambition to staged investment:** The roadmap now calls for a time-boxed pilot, explicit success/kill gates, and a defined ask of $250,000 plus two engineers and one PM for three months.

So, Module 1 asks **“What AI collaboration product should we build?”** 

**Now:**
The current strategy asks **“Can Webex prove that cross-workflow AI follow-through creates enough user and business value to justify scaling?”**
