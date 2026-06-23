# BigQuery Review Prompt

Use this prompt when you want Claude Code to review a BigQuery query for correctness, cost, and maintainability.

```text
Use the bigquery-optimization skill.

Please review this BigQuery query.

Context:
- Purpose: [what the query produces]
- Source tables: [project.dataset.table names]
- Target grain: [one row per what]
- Partition columns: [for large tables]
- Clustering columns: [if known]
- Approximate data size: [GB/TB if known]
- Run cadence: [ad hoc, hourly, daily, scheduled report]

Query:
[paste query here]

Review for:
1. Correctness: source tables, target grain, join keys, join cardinality, row multiplication, null handling, date and timezone handling.
2. BigQuery cost: partition pruning, clustering usage, bytes scanned, wildcard tables, UNNEST behavior, and full-scan risk.
3. Performance: filter pushdown, expensive CTE patterns, window functions, and aggregation grain.
4. Maintainability: readability, naming, unnecessary SELECT *, unnecessary DISTINCT, and hidden assumptions.

Please return:
- Problem Summary
- Findings
- Suggested minimal changes
- Validation queries or checks
- Risks / Notes
```
