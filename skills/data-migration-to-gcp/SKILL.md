---
name: data-migration-to-gcp
description: Use this skill when migrating data to Google Cloud — from on-prem databases (Oracle, SQL Server, Postgres, MySQL), other clouds (Redshift, Snowflake, S3, Azure), data lakes/files (Parquet, CSV, HDFS), or restructuring existing GCP data. Covers tool selection (Datastream, Database Migration Service, BigQuery Migration Service, BigQuery Data Transfer Service, Storage Transfer Service, Dataflow), landing zones, CDC, validation, schema drift, and rollback. This is the FIRST phase before any AI/agent work.
---

# Data Migration to GCP

## Purpose

This skill guides a safe, validated data migration **into Google Cloud** as the foundation
for later analytics and AI work. The target is always GCP (BigQuery / Cloud Storage). The
source may be on-prem, another cloud, files, or an existing GCP project that needs
restructuring. Optimize for the fastest safe path: direct BigQuery load is valid when it
meets validation, replay, audit, schema, and rollback needs.

> This is **Phase B** in the migration → AI flow (see `docs/MASTER-PROMPT.md`). Do not start
> AI/agent work (`gemini-enterprise`, `vertex-ai-agent`, `bigquery-ai`) until migration is
> validated. Before recommending a specific tool, confirm its current name/status with the
> `gcp-docs-research` skill — GCP migration tooling changes often.

## Discovery First (do not skip)

Before choosing a tool, establish:

- **Source system & dialect** — Oracle / SQL Server / Postgres / MySQL / Redshift / Snowflake /
  Teradata / S3 / Azure Blob / on-prem files / existing GCP.
- **Volume & shape** — total size, table count, largest tables, row counts.
- **Change rate & latency** — one-time backfill, or continuous CDC? Acceptable lag (minutes/hours)?
- **Target use** — BI/analytics, ML features, or **AI agent grounding**? This decides how clean
  and well-modeled the landing must be (hand-off to `ai-ready-data-modeling`).
- **Sensitivity** — PII / regulated data? May require DLP inspection, CMEK, VPC Service Controls.
- **Cutover** — can the source go read-only during cutover, or is zero-downtime required?

## Tool Selection Decision Tree

| Source → Target | Pattern | Tool |
|---|---|---|
| Oracle / SQL Server / Postgres / MySQL / AlloyDB → **BigQuery**, continuous | CDC replication | **Datastream** (handles insert/update/delete + schema drift) |
| Self-managed DB → **Cloud SQL / AlloyDB** (lift the DB itself) | Managed migration | **Database Migration Service (DMS)** |
| Redshift / Snowflake / Teradata / other DWH → **BigQuery** | Assess + translate SQL + transfer | **BigQuery Migration Service** (assessment, SQL translation, transfer, validation) |
| Managed SaaS / GCS / other DWH → **BigQuery**, scheduled | Periodic batch load | **BigQuery Data Transfer Service** |
| S3 / Azure Blob / HDFS / on-prem files → **Cloud Storage** | Bulk object transfer or replayable file landing | **Storage Transfer Service** |
| Simple structured source → **BigQuery** | Direct load or BQ landing/staging | BigQuery load jobs, DTS, Datastream, or source-native export/load |
| Any source needing transformation before load | Land then transform | BQ landing/staging or GCS landing → Dataflow/SQL → BigQuery |

Rules of thumb:
- Need every row-level change reflected with low latency → **Datastream**, not batch.
- Need to move the operational DB itself (not just its data into BQ) → **DMS**.
- Migrating a whole data warehouse with lots of SQL to convert → **BigQuery Migration Service**
  (its SQL translation covers many dialects; use it instead of hand-rewriting).
- Just files/objects and replay/audit matters → **Storage Transfer Service** into a GCS landing bucket.
- Clean structured data with stable schema and no need for file replay → direct **BigQuery** load is often faster and simpler.
- Avoid building custom Dataflow jobs when a managed transfer service already covers the path.

## Migration Pattern (choose the fastest safe path)

1. **Target path decision.** Choose direct BigQuery, BQ landing/staging, or GCS landing based on
   source type, volume, latency, transformation needs, replay/audit requirements, and rollback.
   Do not force Cloud Storage when direct BigQuery is faster and safe.
2. **Idempotent loads.** Re-running a load for the same partition/batch must not duplicate rows
   (use MERGE on a natural key, or partition-replace by load date).
3. **Schema drift handling.** Decide up front how new/changed/dropped source columns are handled.
   Datastream auto-replicates added columns; confirm downstream tables tolerate this.
4. **Backfill + CDC split.** For continuous migrations, run an initial backfill, then switch to
   CDC. Confirm the CDC start position overlaps the backfill so no changes are lost.
5. **Validation.** Row counts per table, checksums/aggregate hashes on key columns, and spot
   sampling of high-value rows. Compare source vs. target before declaring success.
6. **Cutover & rollback.** Document the cutover step and a rollback path (keep source live until
   validation passes; keep the landing copy until downstream is confirmed).

## Validation Checklist

- **Row counts** match per table (source vs. BigQuery) within an explained tolerance.
- **Checksums / aggregate hashes** on key numeric and id columns match.
- **Null / type fidelity** — dates, timestamps, timezones, decimals, and NULLs preserved.
- **Encoding** — character sets (UTF-8) and collation handled; no mojibake.
- **Partition / clustering** chosen on the target for downstream query and cost.
- **Schema drift** behavior tested with a deliberately changed source column.
- **Re-run safety** — running the load twice produces the same target state (idempotent).
- **PII handling** — sensitive columns inspected (DLP), encrypted (CMEK), or masked as required.

## Output Format

- **Source → target summary** — what is moving, volume, and target tables/buckets.
- **Recommended tool & why** — with a current GCP doc reference (via `gcp-docs-research`).
- **Migration steps** — target path, backfill, CDC/cutover, ordered and concrete.
- **Validation plan** — exact row-count and checksum queries to confirm fidelity.
- **Risks / rollback** — cost, downtime, schema drift, and how to revert.
- **Hand-off** — what `ai-ready-data-modeling` must do next if the target is AI.

## Things to Avoid

- Starting AI/agent work before migration is validated.
- Forcing a GCS landing zone when direct BigQuery or a BQ landing dataset meets validation, replay,
  audit, performance, and rollback needs.
- Transforming data on the first hop with no recoverable source/target state.
- Choosing batch transfer when the requirement is true low-latency CDC (or the reverse).
- Hand-rewriting warehouse SQL when BigQuery Migration Service translation would do it.
- Declaring success on row counts alone — verify values, not just counts.
- Ignoring schema drift until it breaks a downstream table in production.
- Moving PII/regulated data without DLP, CMEK, or VPC-SC consideration.
- Hardcoding source credentials in scripts instead of Secret Manager.
- Naming a migration tool from memory without confirming its current status in GCP docs.
