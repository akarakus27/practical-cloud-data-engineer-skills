---
name: dataform-engineering
description: Use this skill when reviewing, creating, or refactoring Google Cloud Dataform SQLX models, incremental tables, views, assertions, dependencies, config blocks, and BigQuery-based transformation workflows.
---

# Dataform Engineering

## Purpose

This skill helps Claude Code work safely with Dataform and BigQuery projects. Dataform manages dependencies, runs SQL in BigQuery, and controls table lifecycle - mistakes here affect downstream models, dashboards, and scheduled jobs. Be careful with names, references, and config.

## Dataform Rules

- **Preserve config blocks.** Never remove or silently modify `config { ... }` blocks. They control type, schema, partitioning, clustering, and unique keys.
- **Prefer `${ref()}` over hardcoded references.** Hardcoded `project.dataset.table` strings break across environments and bypass dependency tracking.
- **Do not change schema, database, or table names silently.** Name changes break all downstream references. Flag before changing.
- **Do not convert incremental models to full refresh unless explicitly requested.** Full refresh on a large table is expensive and may not be recoverable in a reasonable time window.
- **Check dependencies before editing.** A model referenced by others cannot be safely renamed or restructured without updating all consumers.
- **Preserve existing project style.** Match the naming conventions, CTE structure, and comment style already in use.
- **Keep SQLX readable.** Long files should use named CTEs. Avoid deeply nested subqueries.
- **Document important assumptions.** If logic depends on non-obvious source behavior, add a short inline comment explaining why.

## Incremental Model Checklist

- **Unique key**: Is a `uniqueKey` defined in the config? Is it the correct grain identifier?
- **Merge key**: Does the merge key match the business grain?
- **Partition field**: Is the table partitioned on the right date/timestamp column?
- **Clustering fields**: Are clustering fields aligned with common filter patterns?
- **Incremental filter**: Is `${ when(incremental(), "WHERE ...") }` present and correct?
- **Late-arriving data**: Does the filter window account for late-arriving records?
- **Duplicate risk**: Can the source produce duplicates that would survive the merge?
- **Backfill strategy**: What happens when the model is run with `--full-refresh`? Is this safe?
- **Schema change behavior**: How does the model behave when a new column is added to the source?
- **Full refresh risk**: Would a full refresh be expensive or cause downstream disruption?

## Assertion Checklist

Review or suggest assertions for:

- **Non-null keys**: Critical ID columns should never be null.
- **Unique keys**: The stated grain should have no duplicates.
- **Accepted values**: Status, type, or category columns should stay within known values.
- **Freshness**: The most recent record should be within an expected time window.
- **Referential integrity**: Foreign keys should resolve to rows in the referenced table.
- **Row count anomalies**: Significant daily row count drops or spikes should be flagged.
- **Date range checks**: No records older than expected or unreasonably far in the future.

## Output Format

- **Model purpose**: What does this model produce and who uses it?
- **Dependencies**: Which models or source tables does it depend on?
- **Incremental logic**: What is the current incremental filter and unique key?
- **Risks**: What could go wrong with this model in production?
- **Recommended change**: The smallest safe change to address the issue.
- **Validation**: How to confirm the change did not alter output.
- **Suggested assertions**: Which assertions are missing and would catch real problems?

## Things to Avoid

- Replacing `${ref()}` with hardcoded references.
- Silently changing target table names or schemas.
- Triggering unnecessary full refresh runs.
- Removing config block fields without understanding their effect.
- Creating deeply nested CTEs that are hard to read or debug.
- Adding assertions that are always true and never catch anything.
