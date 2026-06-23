---
name: bigquery-optimization
description: Use this skill when optimizing or reviewing BigQuery SQL queries, BigQuery table design, partitioning, clustering, incremental processing, wildcard tables, nested data, query cost, and performance issues.
---

# BigQuery Optimization

## Purpose

This skill helps Claude Code review and optimize BigQuery workloads. The goal is to reduce cost and improve performance without changing business logic. Correctness always comes first.

## Optimization Priorities

1. Confirm correctness before touching performance.
2. Reduce bytes scanned - the single largest cost lever.
3. Improve partition pruning so filters eliminate whole partitions.
4. Improve clustering usage so scans are narrowed within partitions.
5. Eliminate repeated scans of the same large table.
6. Remove unnecessary columns from SELECT lists.
7. Avoid expensive joins when simpler alternatives exist.
8. Preserve business logic exactly unless explicitly asked to change it.

## BigQuery Checklist

- **Partition filters**: Is the partition column filtered directly and without wrapping functions?
- **Clustering fields**: Are the clustering columns used in filters or joins?
- **Table scan size**: What is the estimated bytes scanned? Is it acceptable?
- **Wildcard tables**: Are suffix filters tight enough to avoid scanning unnecessary shards?
- **SELECT \***: Are all columns needed, or can the list be narrowed?
- **CTE repeated scans**: Is the same large CTE referenced more than once in a way that triggers repeated reads?
- **Join cardinality**: Is each join one-to-one, many-to-one, or potentially many-to-many?
- **UNNEST row explosion**: Does UNNEST on an array multiply rows unexpectedly?
- **SAFE_CAST usage**: Is CAST used on uncertain input? Prefer SAFE_CAST to avoid runtime errors.
- **QUALIFY usage**: Can a subquery or window function filter be replaced with QUALIFY for clarity?
- **Approximate functions**: Can COUNT(DISTINCT) be replaced with APPROX_COUNT_DISTINCT where exactness is not required?
- **Materialized views**: Would a materialized view reduce repeated computation on stable aggregation patterns?
- **Incremental tables**: Is this a recurring large-table query that would benefit from incremental processing?

## Query Review Steps

1. Identify source tables and their approximate sizes.
2. Identify the target grain - what should one output row represent?
3. Check filters and confirm partition pruning is active.
4. Identify the most expensive joins and check their cardinality.
5. Check for repeated scans of the same large table.
6. Identify any row multiplication risks.
7. Suggest the minimal optimization - one or two specific changes.
8. Suggest a validation query or row count check to confirm nothing changed in output.

## Output Format

- **Main cost driver**: What is causing the most bytes scanned or slot usage?
- **Correctness risks**: Any join, filter, or aggregation that could produce wrong results?
- **Suggested minimal optimization**: The smallest change that reduces cost or improves performance.
- **Expected impact**: Rough estimate of bytes scanned before and after.
- **Validation**: A row count or aggregate check to confirm the output is unchanged.

## Things to Avoid

- Changing business logic for the sake of performance.
- Removing columns or filters without confirming they are unused downstream.
- Using DISTINCT as a default fix for duplicates - find the source instead.
- Changing partitioning or clustering without noting the migration impact on downstream jobs.
- Ignoring late-arriving data behavior when changing incremental filters.
- Rewriting a working query completely when a small targeted change is enough.
