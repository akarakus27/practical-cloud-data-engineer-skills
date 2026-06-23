# Dataform Review Prompt

Use this prompt when you want Claude Code to review a Dataform SQLX model.

```text
Use the dataform-engineering skill.

Please review this Dataform model.

Context:
- Model file: [path/to/model.sqlx]
- Model type: [table, incremental, view]
- Expected grain: [one row per what]
- Unique key: [if incremental]
- Source models or tables: [refs or table names]
- Downstream models: [known dependents]
- Run cadence: [daily, hourly, manual]
- Late-arriving data expectation: [none, 3-day window, 30-day window, unknown]

Model:
[paste SQLX here]

Review for:
1. Correctness: source logic, grain, joins, aggregations, null handling, and duplicate risk.
2. Dataform safety: config block, ${ref()} usage, dependencies, table naming, and downstream breakage.
3. Incremental behavior: unique key, incremental filter, late-arriving data, rerun safety, and backfill strategy.
4. Data quality: useful assertions for uniqueness, non-null keys, accepted values, and freshness.
5. Cost: partition pruning, full scans, and unnecessary expensive transformations.

Please suggest the minimal safe changes only and include a validation checklist.
```
