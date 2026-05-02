# ADR 0002 — Streaming vs Batch CDC for Feature Freshness

**Status:** Accepted  
**Date:** 2023-08

---

## Context

Several ML features are derived from transactional data (Postgres, MySQL) that changes continuously. The feature store's online layer (Redis) must reflect recent changes — stale features cause prediction errors in time-sensitive models (fraud detection, inventory optimization).

The question is how to move transactional changes into the feature store: batch ETL on a schedule, or real-time Change Data Capture (CDC) via a streaming pipeline.

The stakes: our fraud model degrades significantly when features are >6 hours stale. The inventory model tolerates 24-hour staleness. Different use cases have different freshness requirements.

---

## Options Considered

**Option 1: Batch ETL — scheduled feature recomputation**

A daily (or hourly) Spark/dbt job reads from the transactional database, computes features, and writes to the feature store.

*Strengths:* Simple. Reliable. Easy to backfill. Monitoring is straightforward (did the job succeed?). No streaming infrastructure to operate.

*Weaknesses:* Feature freshness is bounded by the job interval. Hourly is typically the finest granularity before the operational overhead (job scheduling, failure handling, compute cost for frequent re-reads of large tables) becomes significant. For the fraud model's 6-hour requirement, hourly is technically adequate but leaves no margin — a single job failure means features are 2 hours stale, and the next successful run brings them to 1 hour, but the model has been operating on stale features.

**Option 2: CDC with Debezium + Kafka → Flink feature computation**

Debezium reads Postgres/MySQL write-ahead logs (WAL) and emits row-change events to Kafka. A Flink job consumes these events, computes features incrementally, and writes to the feature store's online layer (Redis).

*Strengths:* Sub-second to sub-minute feature freshness. Features reflect the actual state of the transactional database within seconds. Only changed rows are processed (not full table scans). Naturally handles high-frequency updates that would overwhelm hourly batch recomputation.

*Weaknesses:* Significant infrastructure: Debezium connector cluster, Kafka, Flink cluster, Kafka Connect workers. Operational complexity is high — each component can fail independently. CDC requires enabling WAL on the source database (requires DBA coordination and adds replication lag load). Feature computation in Flink requires re-implementing feature logic in a streaming model (stateful operations, watermarks, late-arriving events) — non-trivial.

**Option 3: CDC with Debezium → batch feature computation (near-real-time batch)**

CDC events land in S3 (via Kafka → S3 sink connector or Kinesis Firehose). A mini-batch Spark job reads from S3 every 5 minutes and applies changed rows to the feature store. Not true streaming, but significantly fresher than hourly batch.

*Strengths:* Reuses existing Spark feature computation logic. Feature freshness of 5-15 minutes is sufficient for most use cases. Simpler than full Flink streaming — no stateful streaming operators. S3 is durable; events are not lost if the feature computation job is slow.

*Weaknesses:* Not suitable for sub-minute freshness (fraud detection). Requires Kafka or Kinesis for buffering CDC events before Spark reads them. Still requires Debezium for WAL capture.

---

## Decision

Use a tiered approach:
- **Fraud detection features:** CDC + Flink (Option 2) — sub-minute freshness required
- **Inventory + recommendation features:** CDC + 5-minute mini-batch (Option 3) — 15 minutes acceptable
- **Reporting + historical features:** Hourly batch ETL (Option 1) — 24 hours acceptable

Not all features need streaming. Building a full Flink pipeline for features that only need hourly freshness is over-engineering.

**Fraud detection pipeline (Flink):**
- Debezium reads Postgres transaction table WAL
- Kafka topic `cdc.transactions.raw` receives row changes
- Flink job: stateful aggregations (rolling 1-hour transaction velocity per user, rolling 24-hour amount per merchant) → Redis write
- Feature freshness: <60 seconds (measured from Postgres commit to Redis update)

**Inventory/recommendation pipeline (mini-batch):**
- Debezium → Kinesis Firehose → S3 (5-minute delivery windows)
- Spark job triggered every 5 minutes by EventBridge → reads new S3 partitions → computes features → writes to Redis
- Feature freshness: 5-15 minutes

**Historical/reporting (hourly batch):**
- Existing dbt jobs, no changes

---

## Consequences

**Positive:**
- Fraud model feature freshness from 6 hours (batch) to <60 seconds — directly improves model accuracy
- Inventory/recommendation features at 15-minute freshness is a significant improvement from daily batch at low operational overhead
- Hourly batch ETL continues for features that don't benefit from freshness improvements

**Negative:**
- Flink cluster is new infrastructure: adds operational overhead, requires Flink expertise
- Debezium requires WAL changes on the Postgres source — requires DBA coordination and adds ~5% replication overhead
- Three different pipeline patterns to maintain and monitor

**Mitigations:**
- Flink on Kubernetes via FlinkDeployment operator; managed upgrade path
- Freshness SLA monitoring: alert if any fraud feature exceeds 5-minute staleness (3x the target, indicating pipeline degradation before it impacts model quality)
- Fallback: if Flink pipeline fails, fraud model falls back to a more conservative scoring threshold until freshness is restored (business logic fallback, not a technical fix)

---

## Revisit Triggers

- If AWS Managed Service for Apache Flink (formerly Kinesis Data Analytics) matures sufficiently, migrate Flink jobs to reduce operational overhead
- If inventory model freshness requirements tighten to <5 minutes, upgrade mini-batch pipeline to true Flink streaming
- If Postgres WAL overhead becomes a concern at higher transaction volumes, evaluate logical replication slots vs physical slots, or a shadow database pattern for CDC
