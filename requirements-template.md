# Feature Requirements Document Template

Uses the same fictional Payments Squad checkout/KYC scenario as this
portfolio's [agile-delivery-governance-toolkit](../agile-delivery-governance-toolkit),
so you can see a requirement travel from discovery canvas → requirements
doc → sprint backlog across repos, not just within one.

---

## Worked example — Async Fraud Scoring for Checkout

### Problem statement

Checkout currently uses synchronous (v1) fraud scoring, which the Fraud
team is deprecating end of Q3 2026 (tracked as **D-01** in the Agile
toolkit's RAID log). Without migrating to the async v2 API before then,
checkout will lose fraud screening entirely — not a feature gap, a
production risk.

### Success metrics

| Metric | Baseline | Target | How measured |
|---|---|---|---|
| Fraud scoring coverage | 100% (v1, sync) | 100% (v2, async) | % of checkout transactions receiving a fraud score before completion |
| Checkout latency added by fraud scoring | ~180ms (sync v1 call) | < 50ms perceived (async, non-blocking) | P95 checkout completion time, before/after |
| False-positive rate (legitimate transactions flagged) | 2.1% (v1 baseline) | ≤ 2.1% (no regression) | Weekly false-positive rate from Fraud team's own metrics |

### User stories

> As a customer completing checkout, I want fraud screening to add no
> perceptible delay to my purchase, so that a security control doesn't
> feel like friction.

> As a Fraud analyst, I want async scoring results to arrive within 2
> seconds of transaction submission, so that clearly fraudulent
> transactions can still be caught and reversed quickly even though
> scoring is no longer blocking.

### Non-functional requirements

- **Reliability:** if the async fraud-scoring service is unavailable,
  checkout must degrade to a defined fallback (e.g. hold for manual
  review) rather than either blocking all checkouts or silently skipping
  fraud screening entirely.
- **Observability:** fraud-score latency and coverage must be visible on
  a dashboard (see this portfolio's
  [saas-kpi-dictionary-dashboard-pack](../saas-kpi-dictionary-dashboard-pack)
  for the dashboard-spec pattern to use) before this ships to 100% of
  traffic.

### Out of scope (explicitly)

- Changing the fraud-scoring *model or rules themselves* — this is a
  transport/integration change (sync → async), not a fraud-detection
  logic change. Conflating the two is a common way this kind of migration
  scope-creeps.
- Multi-currency checkout — tracked separately on the roadmap (see the
  Agile toolkit's product-roadmap-template.md "Next" section).

### Open questions

| Question | Owner | Needed by |
|---|---|---|
| What's the fallback behavior if async scoring doesn't return within 2 seconds — hold for manual review, or allow with a flag for post-hoc review? | Fraud team + Payments squad, joint decision | Before implementation starts |
| Does the async model change error-handling requirements for partial-failure states (e.g. payment succeeds, fraud score never arrives)? | Priya Nair (Tech Lead) | Sprint 1 of implementation |

---

## Blank template

## [Feature Name]

### Problem statement
[What problem, for whom, and why now — not "here's a feature idea"]

### Success metrics
| Metric | Baseline | Target | How measured |
|---|---|---|---|

### User stories
> As a [role], I want [capability], so that [outcome].

### Non-functional requirements
- **Reliability:**
- **Performance:**
- **Security/compliance:**
- **Observability:**

### Out of scope (explicitly)
-

### Open questions
| Question | Owner | Needed by |
|---|---|---|
