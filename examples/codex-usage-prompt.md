# Pull Request Review Prompt

Use this prompt when you want Claude Code to do a full pull request review using both `AGENTS.md` repository guidance and the `practical-cloud-data-engineer` skill.

```text
Use the repository AGENTS.md as always-on guidance.
Use the practical-cloud-data-engineer skill for this task.

Task:
Review the changed files in this pull request as a practical cloud data engineer.

Focus on:
1. SQL and BigQuery correctness, especially table grain, join cardinality, row multiplication, null handling, date handling, partition pruning, and bytes scanned.
2. Dataform model safety, especially config blocks, ${ref()} usage, incremental filters, unique keys, assertions, and downstream dependencies.
3. Python pipeline safety, especially idempotency, logging, error handling, schema validation, memory usage, and secrets.
4. Airflow / Composer readiness, especially parse-time behavior, retries, timeouts, task dependencies, backfill behavior, and failure notifications.
5. API and streaming safety, especially retry/backoff, idempotency keys, dead-letter queues, rate limits, and duplicate delivery.
6. Concurrency safety, especially overlapping runs, partition writes, lock TTLs, and retry/backfill behavior.
7. Data quality checks, cost risks, and production validation.

Please use this review format:
1. Summary
2. Correctness risks
3. Performance and cost risks
4. Maintainability notes
5. Data quality concerns
6. Suggested minimal changes
7. Validation checklist

Only recommend changes that are useful and concrete. Do not rewrite unrelated code or change business logic silently.
```

For new pipeline planning:

```text
Use the repository AGENTS.md as always-on guidance.
Use the practical-cloud-data-engineer skill for this task.

I want to design a new data pipeline. Start with missing discovery questions only. Then create:
1. docs/SPECIFICATION.md
2. docs/IMPLEMENTATION.md
3. docs/TASKS.md
4. docs/PROMPT.md

Pause for approval after each document before moving to the next one.
```
