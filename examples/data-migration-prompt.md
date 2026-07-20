# Data Migration to GCP Prompt

Use this prompt when you want Claude Code to plan and validate a data migration into GCP — the first phase before any AI/agent work.

```text
Use the data-migration-to-gcp skill. Use the gcp-docs-research skill to confirm any tool name or status before recommending it.

I need to migrate data to GCP. Help me plan it.

Context:
- Source system: [Oracle / SQL Server / Postgres / MySQL / Redshift / Snowflake / S3 / Azure Blob / on-prem files / existing GCP]
- Volume: [total size, table count, largest tables]
- Change rate / latency: [one-time backfill, or continuous CDC; acceptable lag]
- Target use: [BI/analytics, ML features, or AI agent grounding]
- Sensitivity: [PII / regulated data? any residency constraints]
- Cutover: [can source go read-only, or zero-downtime required]
- Budget / SLA: [cost ceiling, freshness SLA]

Please return:
- Problem Summary (what is moving, to where)
- Recommended tool and why, with a current GCP doc reference
- Migration steps (target path: direct BigQuery, BQ landing/staging, or GCS landing; backfill; CDC/cutover)
- Validation plan (row counts, checksums, value fidelity)
- Risks / rollback
- Hand-off note for ai-ready-data-modeling if the target is AI
```
