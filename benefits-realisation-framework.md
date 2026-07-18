# Benefits Realisation Framework

The piece most discovery/requirements toolkits skip entirely: confirming,
*after* delivery, whether the thing that was built actually produced the
outcome it was justified by — not just whether it shipped. Continues the
same async fraud scoring example from
[requirements-template.md](requirements-template.md).

## Why this is a separate step from "the feature shipped"

A requirements document's success metrics (see the worked example) are
*targets*. Benefits realisation is the deliberate, scheduled act of going
back and checking whether those targets were actually hit — and, just as
important, deciding what happens if they weren't. Without this step,
"success metrics" in a requirements doc are decoration, not a commitment.

## The framework

### 1. Baseline (captured *before* delivery — see requirements-template.md)

| Metric | Baseline value | Target | Target date to re-check |
|---|---|---|---|
| Fraud scoring coverage | 100% (v1, sync) | 100% (v2, async) | 30 days post-launch |
| Checkout latency added by fraud scoring | ~180ms | < 50ms perceived | 30 days post-launch |
| False-positive rate | 2.1% | ≤ 2.1% (no regression) | 30 and 90 days post-launch |

### 2. Attribution check (before claiming credit for a metric moving)

Before crediting this specific change for a metric improvement, rule out
other explanations:

- Did anything else ship in the same window that could also explain the
  change (e.g. a separate checkout UI redesign)?
- Is the change consistent across the full customer base, or concentrated
  in a segment that might have other things going on (e.g. a marketing
  campaign targeting one region)?

Skipping this step is how organizations end up with two different features
each claiming credit for the same 2% conversion lift.

### 3. Realisation review (scheduled, not ad hoc)

| Metric | Target | Actual (Day 30) | Actual (Day 90) | Verdict |
|---|---|---|---|---|
| Fraud scoring coverage | 100% | 100% | 100% | ✅ Met |
| Checkout latency added | < 50ms perceived | 35ms | 32ms | ✅ Met |
| False-positive rate | ≤ 2.1% | 2.4% | 2.2% | ⚠️ Regressed at Day 30, recovering by Day 90 |

**Verdict narrative:** async migration met its primary reliability and
latency goals immediately. False-positive rate regressed slightly in the
first 30 days — attributed (per the attribution check above) to the fraud
model needing a brief recalibration window on live async-timing data,
which the Fraud team confirmed and addressed; by Day 90 it recovered to
baseline. **Decision: keep the migration, no rollback needed, but flag the
Day-30 recalibration lag as a lesson for the next async migration.**

### 4. Close the loop back to discovery

The realisation review's findings feed back into this portfolio's other
artifacts, not just a report that gets filed away:

- The false-positive regression becomes a new entry candidate for the
  [Agile toolkit's RAID log](../agile-delivery-governance-toolkit/templates/raid-log.csv)
  for the *next* similar migration (an assumption to test earlier next time).
- If a target is **missed** (not the case here, but the framework must
  handle it) — the requirements doc's Problem Statement should be
  revisited: was the problem actually solved, partially solved, or is
  there a new opportunity to add back to the
  [Opportunity Solution Tree](discovery-canvases.md)?

## Blank template

### Baseline
| Metric | Baseline value | Target | Target date to re-check |
|---|---|---|---|

### Attribution check
- Other changes in the same window:
- Segment consistency check:

### Realisation review
| Metric | Target | Actual (check 1) | Actual (check 2) | Verdict |
|---|---|---|---|---|

**Verdict narrative:**

### Close the loop
- Findings that should feed into a risk register or future discovery work:
