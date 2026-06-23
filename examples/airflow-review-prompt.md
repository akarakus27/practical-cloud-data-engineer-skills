# Airflow Review Prompt

Use this prompt when you want Claude Code to review an Airflow or Cloud Composer DAG.

```text
Use the airflow-composer skill.

Please review this Airflow DAG.

Context:
- File: [dags/example_dag.py]
- Environment: [Airflow version, Composer version if known]
- Schedule: [cron or timetable]
- Purpose: [what the DAG does]
- Downstream dependency or SLA: [dashboard, table, stakeholder, time]
- Known issue: [missed SLA, hanging task, duplicate load, no alert, backfill problem]
- Expected backfill behavior: [catchup on/off, safe backfill window]

DAG:
[paste DAG code here]

Review for:
1. DAG parse-time safety: no heavy work at import time.
2. Idempotency: tasks can rerun safely.
3. Retries and timeouts: configured where needed.
4. Dependencies: clear task ordering and no hidden coupling.
5. Backfill behavior: catchup, start date, and date parameter handling.
6. Failure handling: alerts, callbacks, and operational visibility.
7. Structure: readable DAG, separation of extract, transform, load, validate, and notify.
8. Security: no hardcoded secrets or webhook tokens.

Please provide correctness risks first, then performance and cost risks, maintainability notes, data quality concerns, suggested minimal changes, and a validation checklist.
```
