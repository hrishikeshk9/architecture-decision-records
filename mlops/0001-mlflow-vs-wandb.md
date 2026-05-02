# ADR 0001 — MLflow vs W&B for Experiment Tracking

**Status:** Accepted  
**Date:** 2023-06

---

## Context

ML teams need experiment tracking: log hyperparameters, metrics, artifacts (model checkpoints, evaluation outputs), and associate experiments with code versions. Without this, replicating a result from 3 months ago is a multi-hour archaeology exercise.

We evaluated at a team scale of 6 ML engineers, training models on GPU clusters (Kubernetes), with models deployed via a separate serving pipeline. Budget constraint: the team preferred open-source or low-cost options; commercial tools with per-seat licensing were evaluated but at a disadvantage.

---

## Options Considered

**Option 1: MLflow (self-hosted)**

Open-source experiment tracking, model registry, and serving (MLflow Models). Self-hosted on Kubernetes with a Postgres backend.

*Strengths:* Fully open-source (Apache-2.0). No per-seat cost. Self-hosted means data stays in our infrastructure. Model registry with staging/production promotion natively supported. Integrates with virtually every ML training framework (PyTorch, TensorFlow, HuggingFace, sklearn). Active development by Databricks.

*Weaknesses:* UI is functional but dated compared to W&B. Artifacts are stored in the configured artifact store (S3, GCS, etc.) — artifact management is less polished. Comparison views for hyperparameter sweeps are less interactive. Self-hosting adds operational overhead: upgrades, backup, availability.

**Option 2: Weights & Biases (W&B) managed cloud**

Managed experiment tracking SaaS. Widely adopted in the ML community.

*Strengths:* Best-in-class UI for experiment comparison, sweep visualization, and report generation. Team collaboration features (shared dashboards, comments). No infrastructure to operate. Artifact versioning and lineage is first-class. Integration libraries for every major framework.

*Weaknesses:* Per-seat pricing becomes significant at team scale ($50-100/seat/month). Data is stored on W&B's servers — requires trust in vendor and is an issue for proprietary model training data and checkpoints. Vendor lock-in: migration away from W&B requires rewriting all logging calls and exporting historical data. The free tier has artifact storage limits that our checkpoint sizes exceed.

**Option 3: Custom logging to S3 + DynamoDB**

Build our own lightweight experiment metadata store. Log metrics and params to DynamoDB; store artifacts to S3. Build a minimal query UI.

*Strengths:* Full control. Zero vendor lock-in. Cost is pure AWS infrastructure.

*Weaknesses:* Building and maintaining even a lightweight experiment tracking UI is not differentiating work for the team. We would be rebuilding a solved problem. Development time cost far exceeds any cost savings at our scale.

---

## Decision

Use MLflow self-hosted (Option 1).

Key factors:
1. **Data residency.** Model training data and checkpoints are proprietary. Storing them in a third-party system requires legal/security review that adds months of delay. Self-hosted eliminates this.
2. **Model registry.** MLflow's model registry with staging/production promotion is a prerequisite for our deployment pipeline — models are promoted from `Staging` to `Production` as part of the CI gate. W&B's artifact versioning could be adapted, but MLflow's model registry API is a better fit.
3. **Cost.** At 6 engineers, W&B would cost ~$300-600/month. MLflow on Kubernetes (shared Postgres + S3 artifact store already in use) costs ~$20/month in incremental infrastructure.

The W&B UI advantage is real — our engineers notice the difference. We mitigated this partially by building a set of MLflow custom charts and a shared Grafana dashboard that pulls from MLflow's API for team-level views.

---

## Consequences

**Positive:**
- Zero marginal cost for additional users
- Model registry integrates natively with the serving pipeline's promotion API
- All experiment data and artifacts stay in our VPC

**Negative:**
- MLflow UI is less interactive than W&B for hyperparameter sweep comparison
- Self-hosting adds operational work: MLflow upgrade caused a database migration issue in 2024 that took 4 hours to resolve
- Artifact storage on S3 is managed manually; no automatic garbage collection for old experiment artifacts

**Mitigations:**
- Experiment sweep visualization is done via a custom Grafana dashboard that queries the MLflow API; adequate for our use cases
- MLflow upgrades are tested in a staging MLflow instance before production; migration scripts are tested against a backup
- S3 lifecycle policy archives artifacts for experiments older than 90 days to Glacier; experiments marked `PRODUCTION` are exempt

---

## Revisit Triggers

- If team grows beyond 15 engineers and the MLflow UI becomes a significant productivity bottleneck, re-evaluate W&B with legal review for data residency
- If Databricks (MLflow maintainer) makes significant UI improvements in a release, re-assess the UI gap
- If the model registry use case expands to need features MLflow doesn't support (e.g., model cards, bias/fairness attestation), evaluate dedicated model registry tools (Hugging Face Hub private, Verta)
