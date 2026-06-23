---
name: data-lakehouse-review
description: Use this skill when designing or reviewing a data lakehouse architecture - including open table format selection (Iceberg, Delta Lake, Hudi), BigQuery external tables and BigLake, GCS-based storage layers, partitioning strategies, time-travel and snapshot usage, schema evolution policies, and the decision between a managed warehouse and a lakehouse pattern.
---

# Data Lakehouse Review

## Purpose

This skill helps Claude Code evaluate lakehouse architecture decisions. A lakehouse combines the low-cost storage of a data lake with the query performance and governance features of a data warehouse. The key question is whether the added complexity is justified - most teams working primarily with BigQuery do not need a lakehouse. This skill helps identify when it does make sense and how to design it practically.

## Warehouse vs Lakehouse - When Each Makes Sense

**Stay with a managed warehouse (BigQuery native) when:**
- The team primarily works with SQL and structured data.
- Data sources load cleanly into BigQuery tables.
- The storage cost of BigQuery native tables is acceptable.
- Interoperability with other engines (Spark, Flink, Trino) is not required.
- Governance, lineage, and access control are adequately handled by BigQuery IAM.

**Consider a lakehouse pattern when:**
- Data volumes make native BigQuery storage expensive, but query performance on GCS needs improvement over raw Parquet/Avro.
- The same data must be accessed by multiple query engines (BigQuery + Spark/Dataproc + Flink).
- Time-travel, snapshot isolation, or schema evolution with backward compatibility are hard requirements.
- An open format audit trail is required (e.g., all raw and processed data must be readable without vendor lock-in).
- Data is already on GCS and moving it to native BigQuery tables is impractical at the current volume.

## Open Table Format Comparison

| Property | Apache Iceberg | Delta Lake | Apache Hudi |
|---|---|---|---|
| GCP/BigQuery integration | BigLake + BigQuery Iceberg tables (GA) | BigLake support via Spark connector | Partial, less native |
| Time-travel | Yes, snapshot-based | Yes, log-based | Yes, timeline-based |
| Schema evolution | Full (add, rename, drop, reorder) | Add/rename only (safe), drop is destructive | Full |
| Merge/upsert | Yes (MERGE INTO) | Yes (MERGE) | Yes, optimized for upsert (Copy-on-Write / Merge-on-Read) |
| Compaction | Manual or automated (Spark job) | OPTIMIZE command | Inline or async compaction |
| GCS partitioning | Hidden partitioning (by value, not path) | Directory-based | Partition-based |
| Best fit | Analytical read-heavy, multi-engine | Databricks-native, Spark-heavy | CDC/streaming, write-heavy |

**On GCP: prefer Iceberg** if choosing an open format. It has the strongest BigQuery and BigLake integration, and Google Cloud is investing in Iceberg natively.

## BigQuery + Iceberg (BigLake) Checklist

- Is the Iceberg table registered in the BigLake Metastore or in a Hive Metastore?
- Is the GCS bucket in the same region as the BigQuery dataset?
- Is the service account used for BigLake access granted `roles/biglake.viewer` at minimum?
- Are partitions defined using Iceberg's hidden partitioning (transform functions) rather than directory-based Hive partitioning?
- Is compaction scheduled? Uncompacted small files degrade read performance significantly over time.
- Is time-travel retention configured? Iceberg snapshot expiration must be set or storage grows unbounded.

## Partitioning Strategy

Good partitioning is the single most important performance decision in a lakehouse:

- **Partition by a column that appears in almost every query filter.** Date/event_time is the most common.
- **Avoid high-cardinality partitioning** (e.g., user_id) - it creates millions of small files, which is expensive to list and read.
- **Use Iceberg hidden partitioning** (e.g., `PARTITIONED BY (days(event_time))`) rather than path-encoded Hive-style partitioning. It is more flexible and does not require rewriting data when the partition granularity changes.
- **Right-size file sizes.** Target 128MB-512MB per Parquet file after compaction. Files smaller than 32MB are expensive to read at scale.

## Schema Evolution Policy

Define a schema evolution policy before the first table is in production:

| Change type | Safe? | Action required |
|---|---|---|
| Add nullable column | Yes | No reader changes needed |
| Add non-nullable column with default | Yes (Iceberg) | Confirm readers handle new column |
| Rename column | Yes (Iceberg) | Update all downstream readers |
| Drop column | Destructive | Version the table or keep as hidden column |
| Change type (widening: int->long) | Yes | Confirm readers |
| Change type (narrowing: string->int) | No | Requires rewrite |

Always version breaking schema changes. Drop old columns only after all consumers have migrated.

## Time-Travel and Snapshot Usage

- Use time-travel for auditing ("what did this table look like at T?") and for safe backfills.
- Do not rely on time-travel as a primary backup strategy - snapshot retention windows are limited (typically 7-30 days depending on config).
- Set snapshot expiration on all Iceberg tables: `TBLPROPERTIES ('history.expire.max-snapshot-age-ms' = '604800000')` (7 days).
- Use `AS OF` queries only for debugging and audit - do not build production pipelines that depend on a specific snapshot time.

## Compaction

Without regular compaction, lakehouse tables accumulate small files from streaming writes, incremental merges, and frequent updates. This causes:
- Slow read performance (many small file opens vs few large reads).
- High GCS list operation costs.
- Slower planning time in query engines.

Compact regularly:
- For Iceberg on Dataproc/Spark: run `CALL system.rewrite_data_files('db.table')` on a schedule.
- For BigQuery Iceberg: use the `ALTER TABLE ... OPTIMIZE` command.
- Schedule compaction as a separate Airflow task after the main load completes.

## Review Checklist

- **Format choice justified**: Is Iceberg/Delta/Hudi chosen for a reason, or is native BigQuery being avoided unnecessarily?
- **BigLake vs native**: Is the decision to use external tables vs native BigQuery tables documented with a cost/performance rationale?
- **Region alignment**: Are GCS bucket and BigQuery dataset in the same region?
- **Partitioning**: Is the partition column the one most commonly filtered?
- **File sizing**: Is compaction scheduled? Are file sizes in the 128MB-512MB range after compaction?
- **Schema evolution policy**: Is there a documented policy for adding/removing columns?
- **Snapshot expiration**: Are snapshot and file expiration policies set?
- **Access control**: Is IAM applied at the BigLake table level, not just the GCS bucket level?
- **Multi-engine access**: If other engines (Spark, Flink) also read the table, are they tested after schema changes?

## Output Format

- **Architecture summary**: What is the current or proposed lakehouse design?
- **Justification check**: Is the lakehouse pattern justified for this use case?
- **Format recommendation**: Iceberg, Delta, Hudi, or native BigQuery - and why.
- **Risks**: Compaction lag, small file problem, schema evolution breakage, access control gaps.
- **Recommended changes**: Specific table properties, partition transforms, or compaction schedules.
- **Validation**: How to confirm reads are using partitions correctly (check query plan bytes scanned).

## Things to Avoid

- Choosing a lakehouse pattern because it is technically interesting, not because the team has a genuine requirement for it.
- Using Hive-style directory partitioning with Iceberg - use hidden partitioning instead.
- Skipping compaction - the small file problem will degrade performance within weeks on active tables.
- Granting GCS bucket-level access instead of BigLake table-level access - bucket access bypasses row/column security.
- Keeping time-travel snapshots indefinitely - set expiration policies from day one.
- Building production pipelines that depend on specific snapshot timestamps - snapshots expire.
