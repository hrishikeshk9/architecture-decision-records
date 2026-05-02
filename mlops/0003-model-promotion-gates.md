# ADR 0003 — Model Promotion Gates

**Status:** Accepted  
**Date:** 2023-11

---

## Context

Without defined promotion gates, model deployment is a manual, judgment-dependent process. "Does this model look better?" is not a repeatable standard. We needed a defined set of criteria that must be met before a model transitions from `Staging` to `Production` — criteria that are specific enough to evaluate automatically, and strict enough to catch regressions.

The context: models serve a recommendation feature with measurable business metrics (click-through rate, downstream conversion). We have both offline (backtested on held-out data) and online (A/B test results) evaluation signals.

---

## Options Considered

**Option 1: Offline metrics only — block on Staging eval regression**

A model cannot be promoted unless its offline eval metrics (NDCG, precision, recall on a held-out test set) are above defined thresholds relative to the current Production model.

*Strengths:* Fully automated. Fast promotion cycle (no A/B test wait time). Objective.

*Weaknesses:* Offline metrics are imperfect proxies for online business outcomes. We had multiple incidents where a model improved offline but degraded online due to training/serving distribution shift. Offline metrics alone are insufficient for high-stakes promotion.

**Option 2: A/B test only — promote on statistical significance**

Deploy to Staging, run an A/B test with 10% traffic, promote when the primary business metric (CTR) shows >2% improvement with 95% statistical significance.

*Strengths:* Direct measurement of business impact. Eliminates the proxy metric problem.

*Weaknesses:* A/B test for 2% improvement at 10% traffic typically requires 2-3 weeks to reach significance. High-cadence model iteration (weekly training) cannot complete a full A/B cycle before the next model is ready. Regression detection is slow — a model that degrades performance also takes 2-3 weeks to detect if degradation is <10%.

**Option 3: Layered gates — offline check blocks staging, A/B validates production promotion**

Two gates:
1. **Staging gate (automated):** Offline eval on hold-out set. Must meet absolute thresholds AND not regress vs current Production by >2%.
2. **Production gate (semi-automated):** Shadow mode on 5% of traffic for 48 hours + A/B on 10% for 7 days. Automated check on primary business metric (CTR); manual sign-off required for models that pass metrics but have anomalous behavior in shadow logs.

*Strengths:* Fast feedback on obvious regressions (staging gate catches them in minutes). Business metric validation before full rollout. Shadow mode catches serving infrastructure issues (latency, error rate, memory) before the model affects real users.

*Weaknesses:* 7-day A/B still slows high-cadence iteration. Manual sign-off requirement creates a human bottleneck.

---

## Decision

Use layered gates (Option 3), with the 7-day A/B reduced to 72 hours for models where the change is configuration-only (hyperparameter tuning, no architecture change) and the shadow mode passes cleanly.

**Gate 1 — Staging:**
Automated, blocks merge to Staging:
- Offline NDCG@10 ≥ current Production NDCG@10 - 0.02
- Offline P@1 ≥ current Production P@1 - 0.01
- Feature schema validation: no feature name mismatch vs Feast registry
- Model loading test: inference latency <200ms p99 on test batch

**Gate 2 — Production:**
Semi-automated, blocks merge to Production:
- 48-hour shadow mode: serving error rate <0.1%, p99 latency ≤ current Production p99 + 20%
- 72-hour A/B (or 7-day for major model changes): primary business metric not degraded by >1% at 90% CI
- Automated: if primary metric improves by >3% at 90% CI, auto-approve
- Manual sign-off: required if shadow logs contain any examples of the model producing outputs in anomalous score ranges (possible distribution shift indicator)

**Rollback criteria:**
Automatic rollback if production model error rate exceeds 2% or p99 latency exceeds 2x the pre-deployment baseline for 5 consecutive minutes.

---

## Consequences

**Positive:**
- Staging gate catches offline regressions in <10 minutes; fast feedback loop for model developers
- Shadow mode catches infrastructure issues (container OOM, latency regression) before they hit users
- Business metric gate ensures promotions improve user experience, not just offline proxies

**Negative:**
- 72-hour minimum A/B extends the weekly training → production cycle to 4+ days minimum
- Manual sign-off is a bottleneck if the on-call engineer is unavailable; deployment can be blocked for hours
- Gate configuration (thresholds) requires calibration — too tight means frequent false-positive blocks; too loose misses real regressions

**Mitigations:**
- On-call rotation includes a designated "model promotion approver" role; sign-off is async (Slack + approval button)
- Thresholds are reviewed quarterly and adjusted based on false positive/negative rates from the previous quarter's promotions

---

## Revisit Triggers

- If model iteration cadence increases to daily, reduce A/B to 24 hours with higher required confidence (95% instead of 90%) for configuration-only changes
- If the team adopts online learning (models that update continuously), the staging/production gate model needs fundamental rethinking
- If business metric A/B test power analysis shows that 72 hours is insufficient to detect 1% degradation at current traffic levels, either extend the window or relax the threshold
