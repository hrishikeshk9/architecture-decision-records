# ADR NNNN — Title

**Status:** Draft | Accepted | Superseded by ADR-NNNN | Deprecated  
**Date:** YYYY-MM  
**Supersedes:** (if applicable)

---

## Context

What is the problem? What constraints are we operating under? What is the scale, team capability, compliance requirement, or operational reality that makes this decision non-trivial?

Be specific. "We needed a database" is not context. "We needed a database that supports sub-10ms point lookups for a feature store serving 50k requests/second, operated by a team of 3 with no DBA on call" is context.

---

## Options Considered

### Option 1: [Name]

Brief description.

*Strengths:* ...

*Weaknesses:* ...

### Option 2: [Name]

Brief description.

*Strengths:* ...

*Weaknesses:* ...

### Option 3: [Name] (if applicable)

---

## Decision

What was chosen. Key factors that tipped the decision. Empirical data if available (benchmark results, cost projections, failure analysis).

Be honest about uncertainty. If you chose Option 2 over Option 1 with 60/40 confidence, say so.

---

## Consequences

**Positive:**
- What we gained

**Negative:**
- What we gave up or accepted as a cost

**Mitigations:**
- How we address the negative consequences

---

## Revisit Triggers

Specific, observable conditions under which this decision should be revisited:
- If [metric/event/change] occurs...
- If [technology/tool] reaches [specific maturity level]...
- If [team/scale/compliance context] changes in [specific way]...

Vague triggers ("if things change") are not useful. Be specific.
