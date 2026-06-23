# Data Quality Checks Prompt

Use this prompt when you want Claude Code to design or review data quality checks for a table or pipeline.

```text
Use the data-quality-checks skill.

Please design data quality checks for the following table or pipeline.

Context:
- Table or pipeline: [name and description]
- Grain: [what one row represents]
- Primary key(s): [column(s) that should be unique]
- Critical columns: [columns that must not be null, must be within a range, or have accepted values]
- Source system: [where data comes from]
- Update frequency: [how often the table is refreshed]
- Downstream consumers: [dashboards, models, reports, or APIs that depend on this table]
- Known data issues: [duplicates, late-arriving data, nulls, source system inconsistencies, etc.]
- Current checks: [what checks already exist, if any]

Please:
1. Prioritize the most important checks for this table.
2. Provide example SQL assertions for each check.
3. Recommend a severity level: blocking (pipeline should fail) or warning (flag for review).
4. Suggest alerting behavior for each check type.
5. Flag any checks that would be noisy or low-value given the known characteristics of this data.
```
