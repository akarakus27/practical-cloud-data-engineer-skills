# SQL Review Prompt

Use this prompt when you want Claude Code to review a SQL query for correctness, performance, and production readiness.

```text
Use the sql-review skill.

Please review this SQL query.

Context:
- Database/warehouse: [BigQuery / Snowflake / Postgres / other]
- Purpose: [what this query is supposed to return]
- Target grain: [what one output row represents]
- Known issue: [wrong row count, duplicates, slow performance, null handling, date boundary, etc.]
- How it is used: [dashboard, pipeline, ad hoc, scheduled query, etc.]
- Approximate input table sizes: [row counts or GB if known]

SQL:
[paste query here]

Review for:
1. Correctness: join logic, aggregation grain, null handling, date boundary logic, and duplicate risk.
2. Performance: bytes scanned, filter placement, repeated scans, and unnecessary sorting.
3. Maintainability: hardcoded values, SELECT *, unclear naming, and CTE structure.
4. Validation: suggest a row count or aggregate check to confirm the query returns the right results.

Please identify the root cause of any issue first. Suggest the smallest change that fixes it. Do not rewrite the entire query unless necessary.
```
