---
name: data-observability
description: Use this skill when designing or reviewing data observability for pipelines and data products - including freshness monitoring, anomaly detection, volume checks, schema change detection, lineage tracking, SLA alerting, and operational dashboards for data health. Different from data quality checks, which focus on correctness assertions; observability focuses on visibility, alerting, and incident response.
---

# Data Observability

## Purpose

This skill helps Claude Code design practical observability for data pipelines and data products. The goal is to catch data incidents - late data, missing data, unexpected volume changes, schema breaks, and metric anomalies - before a stakeholder files a ticket. An unmonitored pipeline is not production-ready, regardless of how well it is built.

Data quality checks validate correctness. Data observability answers: is the data flowing? Is it on time? Has anything changed unexpectedly? Who owns the problem?

## Observability Dimensions

| Dimension | Question it answers |
|---|---|
| **Freshness** | Was this table updated when expected? |
| **Volume** | Did the expected number of rows arrive? |
| **Schema** | Did the shape of the data change unexpectedly? |
| **Distribution** | Are values within their normal statistical range? |
| **Lineage** | Which upstream sources affect this table? What does it feed? |
| **SLA** | Did the pipeline complete before the downstream deadline? |
| **Error rate** | Are pipeline jobs failing more than usual? |

## Freshness Monitoring

- Define a **maximum acceptable delay** for each critical table. For a daily table: data older than 26 hours is late. For an hourly table: data older than 90 minutes is late.
- Use `MAX(updated_at)` or `MAX(partition_date)` queries to check freshness programmatically.
- Alert before the downstream SLA is missed, not after.
- For BigQuery: use `INFORMATION_SCHEMA.TABLE_STORAGE` or `__TABLES__` to check `last_modified_time` without scanning table data.

```sql
-- BigQuery: check freshness without scanning the table
SELECT
  table_id,
  TIMESTAMP_MILLIS(last_modified_time) AS last_modified,
  TIMESTAMP_DIFF(CURRENT_TIMESTAMP(), TIMESTAMP_MILLIS(last_modified_time), HOUR) AS hours_since_update
FROM `project.dataset.__TABLES__`
WHERE table_id IN ('orders_daily', 'revenue_summary')
ORDER BY hours_since_update DESC;
```

## Volume Monitoring

- Track daily or hourly row counts per table. Store them in a monitoring table.
- Alert when the current count deviates more than a defined threshold from the trailing average (e.g., +/-30% from the 7-day average).
- Distinguish between expected volume drops (weekends, holidays) and unexpected ones.
- A sudden zero-row count is almost always a pipeline failure, not a business event.

```sql
-- BigQuery: detect volume anomaly vs trailing 7-day average
WITH daily_counts AS (
  SELECT
    DATE(event_date) AS run_date,
    COUNT(*) AS row_count
  FROM `project.dataset.events`
  WHERE event_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 8 DAY)
  GROUP BY 1
),
stats AS (
  SELECT
    run_date,
    row_count,
    AVG(row_count) OVER (
      ORDER BY run_date
      ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING
    ) AS trailing_avg
  FROM daily_counts
)
SELECT *,
  SAFE_DIVIDE(row_count - trailing_avg, trailing_avg) AS pct_change
FROM stats
WHERE run_date = CURRENT_DATE() - 1
  AND ABS(SAFE_DIVIDE(row_count - trailing_avg, trailing_avg)) > 0.3;
```

## Schema Change Detection

- Log the column names and types of critical tables on each pipeline run.
- Alert when columns are added, renamed, removed, or type-changed unexpectedly.
- For BigQuery: query `INFORMATION_SCHEMA.COLUMNS` to detect changes.
- Treat unexpected schema changes as incidents - they silently break downstream consumers.

```sql
-- BigQuery: snapshot current schema for a table
SELECT
  column_name,
  data_type,
  is_nullable,
  CURRENT_TIMESTAMP() AS snapshot_time
FROM `project.dataset.INFORMATION_SCHEMA.COLUMNS`
WHERE table_name = 'orders';
```

## Lineage Awareness

When reviewing a pipeline or table, always ask:
- What are the immediate upstream sources?
- What downstream tables, dashboards, or APIs consume this table?
- If this pipeline fails, who or what is affected?
- Is the lineage documented, or only known by one engineer?

For Dataform: lineage is derivable from `ref()` and `source()` declarations - use it.
For dbt: lineage graph is visible in `dbt docs generate` and `dbt ls`.
For custom Python pipelines: lineage must be explicitly documented or tracked in a catalog.

## SLA and Alerting Design

- Define SLAs for business-critical tables: "The `revenue_daily` table must be updated by 07:00 UTC."
- Set alerts to fire **30-60 minutes before** the SLA deadline, not at the deadline.
- Route alerts to the team that owns the pipeline, not a generic channel everyone ignores.
- Use severity levels: **critical** (revenue or customer-facing data late), **warning** (internal tables, not yet SLA breach), **info** (anomaly detected, no action needed yet).
- Every alert must have an owner, a runbook link, and a resolution path.

## Operational Dashboard for Data Health

A practical data health dashboard should show at a glance:

- Freshness status of top 10-20 critical tables (green/yellow/red).
- Daily row count trends for high-volume tables.
- Pipeline success rate over the last 7 days.
- Open incidents and their age.
- Recent schema changes.

In GCP, this can be built using:
- BigQuery + Looker Studio for freshness and volume tracking.
- Cloud Monitoring + Cloud Logging for pipeline failure alerting.
- Airflow task duration trends in Composer's environment monitoring.

## Output Format

- **Coverage gaps**: Which tables or pipelines have no freshness or volume monitoring?
- **Freshness check**: Is there a freshness SLA defined and monitored?
- **Volume check**: Is there a volume baseline and anomaly threshold?
- **Schema check**: Is there schema change detection for tables with downstream consumers?
- **Alerting**: Are alerts routed to the right owner and firing at the right time?
- **Lineage**: Is the upstream/downstream dependency chain known and documented?
- **Recommended additions**: Specific SQL checks, alert configs, or dashboard panels to add.

## Things to Avoid

- Monitoring every table with the same frequency - prioritize by business impact and SLA.
- Alerts that fire but have no owner and no runbook - these train engineers to ignore alerts.
- Freshness checks that run after the SLA has already been missed - check earlier.
- Volume thresholds that are too tight on high-variance tables (e.g., daily tables with known weekend drops).
- Treating observability as a one-time setup - tables grow, pipelines change, thresholds need review.
- Conflating observability (is data flowing?) with quality (is data correct?) - they are separate concerns with separate tooling.
