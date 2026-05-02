# ADR 0002 — Feature Store: Build vs Buy

**Status:** Accepted  
**Date:** 2023-09

---

## Context

Our ML platform serves models that require low-latency feature lookup at inference time. The features are computed from upstream data pipelines and need to be:
- Available for online serving (p99 <10ms lookup)
- Consistent with the features used during training (training/serving skew is a major source of production model degradation)
- Versioned so that rolling back a model can roll back the corresponding feature definitions

We have ~50 features in production across 3 models, with plans to scale to ~300 features across 10+ models over 18 months.

---

## Options Considered

**Option 1: Build a lightweight feature store (Redis + Postgres)**

A Redis hash for online low-latency lookup, Postgres for feature metadata and versioning, offline features written to S3. A small Python library provides the unified read/write interface.

*Strengths:* Minimal dependencies. We already run Redis and Postgres. Training/serving consistency is enforced by the library interface (same feature names + transformations used in both paths). Total infrastructure cost is marginal.

*Weaknesses:* We own the design, which means we own the edge cases: backfill logic, point-in-time correctness, time-travel queries for training set generation. These are hard problems. The "lightweight" store often grows into a half-implemented feature store with all the complexity and none of the polish.

**Option 2: Feast (open-source)**

CNCF feature store. Supports online (Redis) and offline (Parquet, BigQuery, Spark) stores. Python SDK. Active development.

*Strengths:* Point-in-time correct training set generation is handled. Feature definitions as code (feature view definitions committed to git). Multi-store architecture (online + offline) designed in, not bolted on. Offline/online consistency enforced by the framework.

*Weaknesses:* Feast has significant operational complexity. The feast apply + materialize pipeline requires careful orchestration. We encountered Feast stability issues in versions 0.25-0.30 (feature server failures, materialization job failures) that required significant debugging. Documentation quality is inconsistent. Team learning curve is steep.

**Option 3: Tecton (managed)**

Managed feature platform. Handles materialization, backfills, monitoring, and serving infrastructure.

*Strengths:* Best-in-class point-in-time correctness. Automated backfills. Built-in feature monitoring and drift detection. Reduces team operational burden significantly.

*Weaknesses:* Expensive ($50k+ annually at our scale). Vendor lock-in is high — feature definitions are in Tecton's DSL. Data must be accessible to Tecton's compute (requires careful VPC peering configuration).

**Option 4: Hopsworks Feature Store**

Open-source (free tier) or managed. Strong on training/serving consistency and point-in-time correctness.

*Strengths:* Mature. Strong batch feature pipelines. Good Python API.

*Weaknesses:* Java-based serving layer adds operational complexity for a Python team. Deployment on Kubernetes requires more resources than Feast. Free tier has limitations; enterprise tier is not cheap.

---

## Decision

Use Feast (Option 2) for features that require online/offline consistency, with a staged rollout starting with the highest-value features.

Key factors:
1. **Point-in-time correctness** is non-negotiable for training set generation. Building this correctly from scratch (Option 1) is a multi-month engineering project; the ad-hoc Redis + Postgres approach we previously used had a subtle timestamp bug that caused a 2% accuracy regression that took weeks to diagnose.
2. **Tecton cost** is prohibitive at our budget.
3. **Feast maturity** improved significantly in 0.32+; we tested on a pinned version after stability issues in earlier releases.

We did NOT adopt Feast for all features immediately. Rollout strategy:
1. Start with 10 high-traffic, high-value features for the primary recommendation model
2. Build operational experience (materialization pipeline, feature monitoring, serve latency)
3. Expand to remaining features once the team is comfortable with operations

---

## Consequences

**Positive:**
- Training/serving skew eliminated for Feast-managed features (previously, ad-hoc code had drifted between training and serving pipelines)
- Point-in-time correct training sets are a 3-line Feast SDK call vs the 200-line custom join logic we previously wrote
- Feature definitions in git — feature versioning is free

**Negative:**
- Feast adds operational complexity: materialization jobs, feature server, registry
- Feast materialization failures are silent by default in some versions — required adding explicit failure alerting
- Features not yet migrated to Feast still have the old skew risk; migration is ongoing

**Mitigations:**
- Materialization pipeline is a Kubernetes CronJob; failures alert to PagerDuty
- Schema validation on feature retrieval: serving code validates that the feature schema matches what the model was trained on, alerting on mismatch before it causes a silent quality regression
- Feature server is horizontally scaled; no single point of failure

---

## Revisit Triggers

- If feature count grows beyond 500 and Feast operational overhead becomes a full-time job, evaluate Tecton at that scale (unit economics improve)
- If team migrates to Databricks or BigQuery as primary data platform, evaluate native feature store integrations
- If Feast stability in a new major version regresses significantly, evaluate Hopsworks as an alternative
