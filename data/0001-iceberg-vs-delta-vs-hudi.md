# ADR 0001 — Iceberg vs Delta vs Hudi for the Lakehouse

**Status:** Accepted  
**Date:** 2023-03

---

## Context

We are building a data lakehouse on S3. Our use cases:
- ML training data sets: append-heavy, read by Spark training jobs, snapshots needed for reproducibility
- Feature engineering: upserts required (features computed from changing upstream data)
- Audit/compliance tables: immutable append, time-travel queries required

The table format choice determines which engines we can use, how schema evolution works, and how we handle the upsert + time-travel requirements simultaneously.

We are primarily a Python/PySpark shop with Spark 3.4 as the compute engine. We also use Trino for ad-hoc SQL queries.

---

## Options Considered

**Option 1: Apache Iceberg**

ACID table format. Rich schema evolution. Hidden partitioning (writes are partition-aware without explicit partition columns). Time travel via snapshot isolation. Strong Spark, Trino, DuckDB, and PyIceberg support.

*Strengths:* Best-in-class schema evolution — you can add, drop, rename, and reorder columns without rewriting data. Hidden partitioning simplifies schema design significantly. Trino integration is first-class (Trino originally developed Iceberg). Snapshot isolation for time travel is clean and easy to reason about. PyIceberg enables Python-native table operations without needing a Spark session.

*Weaknesses:* Upsert performance is weaker than Delta or Hudi on large merge operations (row-level deletes require file rewriting). Iceberg v1 table format (before v2/Merge-on-Read) rewrites data files on every update, which is expensive for high-frequency upserts.

**Option 2: Delta Lake (OSS)**

ACID table format by Databricks, open-sourced. Excellent Spark integration. Change Data Feed for downstream consumers. Z-ordering for query optimization.

*Strengths:* Mature Delta Sharing protocol. Z-ordering significantly improves selective query performance on high-cardinality columns. Change Data Feed is powerful for streaming CDC use cases. Delta Live Tables (if using Databricks) adds pipeline management.

*Weaknesses:* Trino support is weaker than Iceberg — Delta Trino connector requires a separate process (Delta Standalone) and has historically lagged Spark-side features. Schema evolution is good but not as rich as Iceberg (rename support was added late). Strong dependency on Spark; PyDelta is less mature than PyIceberg. Without Databricks, some Delta features (Liquid Clustering, serverless compute) are unavailable.

**Option 3: Apache Hudi**

ACID table format with Copy-on-Write (CoW) and Merge-on-Read (MoR) table types. Strong upsert performance via MoR. Incremental query support.

*Strengths:* Best upsert performance of the three for high-frequency, row-level updates. MoR tables avoid rewriting base data files on every update (log files merged on read). Native incremental query API is powerful for streaming use cases.

*Weaknesses:* Operational complexity is higher than Iceberg or Delta. Hudi's metadata table and timeline components require maintenance. Schema evolution is more limited. Trino integration is less mature. Community and ecosystem adoption is narrower than Iceberg or Delta.

---

## Decision

Use Apache Iceberg (Option 1) as the primary table format.

Key factors:
1. **Trino is our primary ad-hoc SQL engine.** Iceberg's Trino integration is first-class, maintained by the same community. Delta's Trino connector is a second-class citizen.
2. **Schema evolution requirements.** ML feature tables evolve frequently: new features are added, old ones are deprecated, some are renamed for clarity. Iceberg's schema evolution handles all of these without rewriting data.
3. **Reproducibility for ML training.** Iceberg's snapshot isolation enables training jobs to reference a specific table snapshot by snapshot ID, ensuring that re-training from a past snapshot produces exactly the same dataset. This is critical for experiment reproducibility.
4. **Python-native access.** PyIceberg allows direct Python interaction with Iceberg tables without a Spark session, enabling lightweight ML scripts to read feature data directly.

The upsert performance limitation is mitigated by Iceberg v2 (Position Deletes and Equality Deletes enable MoR-style updates). We upgraded to Iceberg v2 format for all upsert-heavy tables.

---

## Consequences

**Positive:**
- Schema evolution is change-without-rewrite; feature engineers can add columns without coordinating with data platform team on a backfill operation
- Snapshot-based reproducibility: training jobs are tagged with the Iceberg snapshot ID they used, enabling exact replay
- Trino queries on Iceberg tables perform at native Trino speed without connector workarounds

**Negative:**
- Upsert performance on v1 tables is poor; required upgrading all upsert-heavy tables to v2 (a one-time migration)
- Iceberg catalog (Hive Metastore or AWS Glue) must be available for all reads and writes — additional infrastructure dependency
- PyIceberg is less mature than PySpark + Iceberg; some operations (table maintenance, snapshot expiry) still require Spark

**Mitigations:**
- AWS Glue as Iceberg catalog: serverless, no maintenance, integrates with both Spark and Trino
- Snapshot expiry and orphan file cleanup run as weekly Spark jobs; Iceberg's `expire_snapshots` procedure handles this with configurable retention
- v2 format migration was done in place (Iceberg supports in-place format upgrade); no data rewrite required

---

## Revisit Triggers

- If we adopt Databricks as primary compute, re-evaluate Delta Lake (Liquid Clustering, Delta Live Tables become available)
- If Hudi MoR performance becomes critical for a new streaming use case not met by Iceberg v2 equality deletes, evaluate a hybrid: Iceberg for batch/analytical tables, Hudi for high-frequency upsert tables
- If PyIceberg reaches 1.0 and matures for production table operations without Spark, validate and potentially drop Spark dependency for maintenance operations
