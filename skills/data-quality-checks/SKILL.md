---
name: data-quality-checks
description: Use this skill when designing or reviewing data quality checks, assertions, validation queries, reconciliation logic, freshness checks, duplicate checks, null checks, and production data monitoring.
---

# Data Quality Checks

## Purpose

This skill helps Claude Code design practical data quality checks. Good data quality work catches real problems before stakeholders do, is actionable when it fails, and does not create alert fatigue. Start simple - a few targeted SQL assertions catch most production issues.

## Core Data Quality Dimensions

- **Completeness**: Are all expected rows present? Are required columns populated?
- **Uniqueness**: Are the primary or business keys unique at the expected grain?
- **Validity**: Are values within expected ranges, formats, or accepted sets?
- **Consistency**: Do related tables agree on the same facts?
- **Freshness**: Was the table updated within the expected time window?
- **Accuracy**: Do computed metrics match source system counts or known reference values?
- **Reconciliation**: Does the row count or aggregate in the target table match the source?
- **Referential integrity**: Do foreign keys resolve to rows in the referenced table?

## Practical Checks

Prioritize these checks first. Each one catches a distinct class of real production failures:

| Check | What it catches |
|---|---|
| Row count | Missing data, pipeline failures, or upstream drops |
| Duplicate keys | Bad joins, double-loading, or incorrect unique key logic |
| Null keys | Broken foreign keys, failed lookups, incomplete extraction |
| Accepted values | Upstream schema changes or bad data from source systems |
| Date range | Records outside expected windows - future dates, ancient history |
| Freshness | Pipeline failures, late data, or stale dashboards |
| Source-to-target reconciliation | Partial loads or transformation errors |
| Metric reconciliation | Computed totals that don't match source aggregates |
| Referential integrity | Orphaned records after upstream changes |
| Row count anomaly | Sudden spikes or drops that suggest upstream or pipeline issues |

## When to Use Lightweight SQL Assertions

Start with simple SQL assertions for most tables. A `SELECT COUNT(*)` check and a null key check in a Dataform assertion or a standalone validation query is often enough to catch 80% of production data issues. These are easy to write, easy to run, and easy to understand.

Use lightweight assertions for:
- Tables owned by one team with stable upstream sources.
- Checks that need to run daily and be fast.
- Cases where the failure signal is clear enough to act on without additional context.

## When to Use a Framework

Consider a dedicated data quality framework (such as dbt tests, Dataplex, or Soda) when:
- Checks are standardized across many tables and need consistent management.
- Quality results need to be stored, trended, and reviewed over time.
- Multiple teams need to own and maintain checks independently.
- Severity levels, alerting routing, and SLA tracking are required operationally.

Do not adopt a framework just because it exists - the overhead is only worth it when the scale and coordination needs justify it.

## Output Format

- **Critical tables/entities**: Which tables are most important to check, and why?
- **Suggested checks**: A prioritized list of checks with the dimension they cover.
- **Example SQL assertions**: Ready-to-run queries or Dataform assertions for each check.
- **Alerting recommendations**: What failure threshold should trigger an alert, and who should be notified?
- **Risk level**: Which failures are blocking (pipeline should stop) vs. warning (flag for review)?

## Things to Avoid

- Adding too many low-value checks that generate noise and train engineers to ignore alerts.
- Checks that fire on known acceptable conditions - every alert should be actionable.
- Checks with no clear owner - someone must be responsible for investigating and resolving failures.
- Blocking entire pipelines on non-critical checks - use severity levels.
- Checks so complex they require debugging to understand why they failed.
