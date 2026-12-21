# Kill Switch Audit

CURRENT SETUP
Primary provider: OpenAI
Integration depth: Multi-provider routing
Time to switch today: 3 months

STRESS TEST
If pricing doubles: AI cost per user would rise which would pressure the margins
If ToS restricts use case: **Plan:**

1. **Confirm scope:** Have legal/procurement review the change, effective date, affected features, data, and existing customer commitments.
2. **Contain exposure:** Stop or disable the affected AI workflow if its use is no longer permitted. Tell impacted users what’s paused and offer a safe manual or non-AI path.
3. **Assess alternatives:** Check another provider or an approved self-hosted model for contractual fit, data handling, quality, latency, and cost.
4. **Validate before switching:** Run your golden, negative, and edge-case datasets. Require the alternative to meet the reliability bar for meeting prep, briefs, and task extraction.
5. **Switch safely:** Route traffic through your provider abstraction layer, roll out gradually, monitor errors and user corrections, and keep a rollback option.
6. **Close the loop:** Update vendor records, privacy notices, customer commitments, and the incident review with the decision and timeline.
Risk level (from integration): Low risk

THREE ACTIONS
This week: Test whether users return to the daily brief and meeting prep, and whether those features improve follow-through or save time. Agree on success and kill criteria before the pilot.
This month: Build a representative golden dataset with edge cases; measure supported claims, correct owners and dates, uncertainty handling, and latency. Require confirmation for shared actions
This quarter: 3. Track AI cost by feature and user, put model calls behind a provider-neutral layer, and test a fallback provider against the same quality bar before relying on it.

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | | H / M / L | |
| **Abstraction** | | H / M / L | |
| **Routing** | | H / M / L | |
| **Eval** | | H / M / L | |

## Portability Score
<!-- Ready / Partial / Locked -->

## If [primary vendor] doubles pricing tomorrow:
<!-- What's your 48-hour response? -->

## If [primary vendor] ships a competing product:
<!-- What's defensible that they can't replicate? -->
