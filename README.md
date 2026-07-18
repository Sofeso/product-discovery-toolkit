# Product Discovery Toolkit

A requirements document template, two discovery canvases (Opportunity
Solution Tree + Assumption Mapping), and a benefits realisation framework —
following one feature (migrating checkout to async fraud scoring) from
"why are we even considering this" through "did it actually work" —
sharing the same fictional Payments Squad used in this portfolio's
[agile-delivery-governance-toolkit](../agile-delivery-governance-toolkit).

## Contents

| File | What it is |
|---|---|
| [discovery-canvases.md](discovery-canvases.md) | Opportunity Solution Tree (outcome → opportunities → candidate solutions) and an Assumption Mapping canvas (risk vs. evidence) for the leading candidate |
| [requirements-template.md](requirements-template.md) | Full requirements doc: problem statement, success metrics, user stories, NFRs, explicit out-of-scope, open questions |
| [benefits-realisation-framework.md](benefits-realisation-framework.md) | Baseline → attribution check → scheduled realisation review → closing the loop back into discovery/risk artifacts |

## The through-line

Discovery, requirements, and delivery toolkits are usually three separate
documents with no visible connection between them. Here, one candidate
solution — async fraud scoring — travels through all four artifacts:

1. **Discovery**: it starts as one candidate solution among several on the
   Opportunity Solution Tree, justified by a specific customer opportunity.
2. **Validation**: its two riskiest assumptions get flagged by the
   Assumption Map *before* a requirements doc is even written for it.
3. **Requirements**: the requirements doc's success metrics are the same
   assumptions the canvas flagged as needing evidence, now as target numbers.
4. **Realisation**: the benefits framework checks those exact targets
   after launch — including an honest example of a metric that regressed
   before recovering, not just a tidy "everything succeeded" story.

## Reusing this

- Swap in your own outcome, opportunities, and candidate solutions in the
  Opportunity Solution Tree — the framework (outcome → opportunity →
  solution, always traceable) is the reusable part.
- The Assumption Map's quadrants (test first / validated / low priority /
  monitor) apply to any candidate solution, not just this one.
- The benefits realisation framework's four steps (baseline, attribution
  check, scheduled review, close the loop) are the reusable structure —
  the specific metrics are this example's, not universal ones.

## License

Licensed under [CC BY 4.0](LICENSE) — reuse and adapt freely, including
commercially, with attribution.

## Disclosure

Drafted with AI assistance (Claude), including the worked example
scenario, and reviewed by a human before publishing.
