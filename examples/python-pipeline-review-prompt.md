# Python Pipeline Review Prompt

Use this prompt when you want Claude Code to review or minimally refactor a Python ETL/ELT pipeline.

```text
Use the python-etl-pipeline skill.

Please review this Python data pipeline.

Context:
- File: [path/to/pipeline.py]
- Purpose: [what the pipeline does]
- Source: [API, GCS, database, Pub/Sub, file, etc.]
- Destination: [BigQuery table, GCS path, database, etc.]
- Expected volume: [rows or GB per run]
- Run cadence: [Airflow schedule, Cloud Run job, manual, etc.]
- Known issue: [duplicates, failures, slow runtime, schema drift, memory errors, etc.]
- Retry behavior: [what happens when the job retries]

Code:
[paste code here]

Review for:
1. Idempotency: can the pipeline safely rerun without duplicate or missing data?
2. Correctness: transformations, joins, null handling, date handling, and schema assumptions.
3. Error handling: specific exceptions, failed API calls, failed loads, and partial writes.
4. Logging and observability: row counts, source and destination names, run timestamps, and useful failure context.
5. Memory safety: chunking, streaming, pagination, and avoiding unnecessary full in-memory loads.
6. Security: secrets, credentials, and connection strings.
7. Maintainability: small functions, clear responsibilities, useful type hints, and no unnecessary classes.

Please identify the root cause of the issue if possible, suggest the smallest safe fix, and include validation steps.
```
