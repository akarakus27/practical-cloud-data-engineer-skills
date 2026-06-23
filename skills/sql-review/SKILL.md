---
name: sql-review
description: Use this skill when reviewing SQL queries for correctness, readability, performance, join logic, aggregation grain, duplicates, null handling, date logic, maintainability, and production readiness.
---

# SQL Review

## Purpose

This skill reviews SQL like a practical senior data engineer. The primary concern is correctness - a fast query that returns wrong results is worse than a slow query that returns the right ones. Performance matters second.

## SQL Review Checklist

- **Source tables**: Are the correct raw, staging, or mart tables used?
- **Target grain**: What should one output row represent? Is this clearly defined?
- **Join keys**: Are they stable, non-null, and unambiguous?
- **Join type correctness**: Is each LEFT / INNER / FULL OUTER appropriate for the business intent?
- **Join cardinality**: Is each join one-to-one, many-to-one, or potentially many-to-many?
- **Row multiplication risk**: Can any join silently duplicate rows?
- **Aggregation grain**: Does the GROUP BY match the intended output grain?
- **Duplicate handling**: Are duplicates addressed at the right level and for the right reason?
- **Null handling**: Can null join keys, null measures, or null filters change results unexpectedly?
- **Date filters**: Are date filters correct, inclusive/exclusive as intended, and aligned with partition columns?
- **Timezone assumptions**: Are TIMESTAMP values converted explicitly? Are assumptions documented?
- **Hardcoded values**: Are there hardcoded dates, IDs, or thresholds that should be parameters?
- **SELECT \***: Are only the needed columns selected?
- **Unnecessary DISTINCT**: Is DISTINCT hiding a join or modeling problem?
- **Window functions**: Are PARTITION BY and ORDER BY correct and deterministic?
- **CTE readability**: Are CTEs named clearly and scoped appropriately?
- **Filter placement**: Are filters applied as early as possible to reduce intermediate row counts?

## Correctness Risks

Common issues to flag:

- **Many-to-many joins** that silently multiply rows.
- **Wrong aggregation grain** - GROUP BY on fewer columns than needed, causing rolled-up values.
- **Hidden duplicates** - source data has duplicates that propagate through.
- **Date boundary errors** - off-by-one on date ranges, wrong BETWEEN behavior, mixing dates and timestamps.
- **Null key joins** - rows with null keys match nothing in INNER JOIN but can cause unexpected rows in LEFT JOIN.
- **Inconsistent filters** - the same date column filtered differently in different CTEs.

## Performance Risks

- Scanning unnecessary columns with SELECT *.
- Filtering too late - applying date or ID filters after expensive joins.
- Repeated subqueries or CTEs that scan the same large table multiple times.
- Unnecessary ORDER BY in intermediate CTEs or subqueries.
- Large cross joins or unintended Cartesian products.

## Output Format

- **Query purpose**: What is this query supposed to produce?
- **Correctness findings**: Any logic that produces wrong results or is risky.
- **Performance findings**: Expensive patterns that could be improved.
- **Maintainability findings**: Hardcoded values, unclear naming, or structure that will cause problems later.
- **Minimal recommended changes**: The smallest set of changes to address real issues.
- **Validation checks**: A row count, aggregate, or spot check to confirm output is correct.

## Things to Avoid

- Rewriting the entire query when only one join or filter is wrong.
- Using DISTINCT blindly without understanding why duplicates exist.
- Assuming grain - confirm the intended grain before reviewing aggregation logic.
- Optimizing performance before confirming the query is correct.
- Suggesting style changes when the query logic is the actual problem.
