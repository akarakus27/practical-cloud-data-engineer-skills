# dbt Review Prompt

Use this prompt when you want Claude Code to review a dbt model, test, or project configuration.

```text
Use the dbt-analytics-engineering skill.

Please review this dbt model.

Context:
- dbt version: [dbt-core version or dbt Cloud]
- Warehouse: [BigQuery / Snowflake / Redshift / DuckDB]
- Model path: [models/staging/stg_orders.sql or similar]
- Model type: [view / table / incremental / ephemeral]
- Expected grain: [one row per what]
- Unique key (if incremental): [column(s)]
- Downstream models or exposures: [what uses this model]
- Known issue: [build failure, wrong row count, missing tests, slow materialization, etc.]

Model SQL:
[paste SQL here]

Schema YAML (if exists):
[paste schema.yml block here]

Review for:
1. Correctness: grain, join logic, null handling, and transformation accuracy.
2. dbt safety: ref() usage, materialization choice, naming conventions, and downstream breakage risk.
3. Incremental logic (if applicable): unique_key, watermark filter, late data handling, full-refresh safety.
4. Tests: are not_null, unique, accepted_values, and relationships tests in place for key columns?
5. Maintainability: column naming, documentation, and project convention alignment.

Please suggest the minimal safe changes and include the dbt build command to validate.
```
