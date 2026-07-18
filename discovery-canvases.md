# Discovery Canvases

Two canvases used before a requirements document is even worth writing —
they're for figuring out *whether* and *what* to build, not documenting a
decision already made. Both use the same Payments Squad scenario as
[requirements-template.md](requirements-template.md).

## Opportunity Solution Tree

Based on [Teresa Torres' Opportunity Solution Tree](https://www.producttalk.org/opportunity-solution-tree/)
framework — connects a business outcome to customer opportunities
(unmet needs/pain points, from research) to candidate solutions, so a
solution is never chosen without a traceable line back to a real
opportunity.

```mermaid
flowchart TB
    Outcome["Desired Outcome:\nReduce checkout abandonment rate\nfrom 18% to 12%"]

    Outcome --> Opp1["Opportunity:\nCustomers abandon when checkout\nfeels slow (fraud check delay)"]
    Outcome --> Opp2["Opportunity:\nInternational customers can't pay\nin their local currency"]
    Outcome --> Opp3["Opportunity:\nReturning customers re-enter\npayment details every time"]

    Opp1 --> Sol1a["Solution:\nAsync fraud scoring\n(this repo's worked example)"]
    Opp1 --> Sol1b["Solution:\nProgress indicator during\nfraud check"]

    Opp2 --> Sol2a["Solution:\nMulti-currency checkout\n(Agile toolkit roadmap: 'Next')"]

    Opp3 --> Sol3a["Solution:\nStored payment methods\n(Agile toolkit roadmap: 'Later')"]
```

### How to read this

- **Outcome** is a measurable business result, not a feature.
- **Opportunities** come from customer research (support tickets, session
  recordings, interviews) — each one should be traceable to real evidence,
  not assumed.
- **Solutions** are candidates, not commitments — a solution box on this
  tree hasn't been validated yet; that's what
  [the assumption map below](#assumption-mapping-canvas) is for.
- Notice **Opp1** has two candidate solutions — the tree deliberately
  doesn't jump straight from opportunity to a single solution; comparing
  candidates is the point.

## Assumption Mapping Canvas

A 2x2 (Evidence: weak↔strong, Risk if wrong: low↔high) for the leading
candidate solution — **async fraud scoring** — before committing engineering
time to it. Based on the assumption-mapping approach from
*Testing Business Ideas* (Bland & Osterwalder).

```mermaid
quadrantChart
    title Assumption Map — Async Fraud Scoring
    x-axis Weak Evidence --> Strong Evidence
    y-axis Low Risk if Wrong --> High Risk if Wrong
    quadrant-1 Test first (high risk, weak evidence)
    quadrant-2 Validated, proceed
    quadrant-3 Low priority to test
    quadrant-4 Monitor, don't over-invest in testing
    "Fraud team's v2 API will be ready in time": [0.3, 0.85]
    "Async scoring won't increase fraud losses": [0.4, 0.9]
    "2-second async response is fast enough for analysts": [0.6, 0.5]
    "Customers perceive faster checkout as better": [0.8, 0.3]
```

### Reading this map

- **"Fraud team's v2 API will be ready in time"** and **"Async scoring
  won't increase fraud losses"** both land in "test first" — high risk if
  wrong, and not yet backed by strong evidence. These are exactly the two
  assumptions the [requirements template's Open Questions section](requirements-template.md#open-questions)
  is built to force a decision on before implementation, not after.
- **"Customers perceive faster checkout as better"** is in the
  lowest-priority quadrant — it's a reasonably safe assumption backed by
  general UX research, so it doesn't need a dedicated validation
  experiment before proceeding.

### Blank assumption map template

List your candidate solution's underlying assumptions, then plot each one:
- **X-axis:** how strong is the evidence you already have for this assumption?
- **Y-axis:** how bad would it be if this assumption turned out to be wrong?

Anything in the top-left (weak evidence, high risk) gets tested — via a
prototype, a small experiment, a spike, or direct research — before
committing full engineering effort.
