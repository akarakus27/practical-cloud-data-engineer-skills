---
name: airflow-composer
description: Use this skill when reviewing, creating, or refactoring Apache Airflow or Google Cloud Composer DAGs, including scheduling, dependencies, retries, idempotency, backfills, task design, alerts, and orchestration reliability.
---

# Airflow / Composer

## Purpose

This skill helps Claude Code review Airflow and Cloud Composer workflows. A broken DAG in production causes missed SLAs, duplicate data, or silent data loss. The goal is to catch reliability, idempotency, and operational gaps before they become incidents.

## DAG Review Checklist

- **DAG readability**: Is the DAG file easy to scan? Are task names descriptive?
- **Schedule**: Is the cron or timetable correct? Is it aligned with upstream data availability?
- **Start date**: Is the start date set correctly? Is it in the past? Is it a static value, not `datetime.now()`?
- **Catchup behavior**: Is `catchup` intentional? If `True`, is backfill safe and scoped?
- **Task dependencies**: Are dependencies clear and explicit? Are there hidden execution order assumptions?
- **Retries**: Are retries configured where transient failures are possible?
- **Retry delay**: Is the retry delay appropriate - not too short to hammer a struggling system?
- **Execution timeout**: Are tasks that can hang indefinitely given a timeout?
- **SLA or alerting**: Are failure callbacks or SLA misses configured for production DAGs?
- **Idempotency**: Can every task be safely re-run for the same execution date without creating duplicates or side effects?
- **Backfill behavior**: If backfilled, will tasks behave correctly for historical dates?
- **Task naming**: Are task IDs stable and descriptive? Renaming task IDs breaks existing run history.
- **Task grouping**: Are related tasks grouped for readability in larger DAGs?
- **Failure handling**: Is there a meaningful `on_failure_callback`? Will an engineer be alerted?

## Airflow Best Practices

- **Avoid heavy work during DAG parsing.** Imports, database connections, API calls, and expensive logic at module level slow down the scheduler and can cause parse errors.
- **Keep DAG files lightweight.** Business logic belongs in operators or callable functions, not inline DAG code.
- **Separate responsibilities into distinct tasks.** Extract, transform, load, validate, and notify should each be their own task where practical.
- **Use Airflow connections and variables for configuration.** Do not hardcode URLs, bucket names, project IDs, or credentials.
- **Never hardcode secrets.** Use Secret Manager, Airflow connections, or environment variables.
- **Keep tasks atomic.** Each task should do one thing and do it completely. Mixed-responsibility tasks are hard to retry and debug.
- **Make every task safe to retry.** If a task runs twice for the same execution date, the result should be identical.

## Composer / GCP Notes

- Use dedicated service accounts per DAG or DAG group - not the default Composer service account for everything.
- BigQuery operators should specify project, dataset, and location explicitly - do not rely on environment defaults.
- GCS paths in operators should be explicit and parameterized with execution date where relevant.
- Resources should be in the same region as the Composer environment to avoid cross-region latency and egress costs.
- Enable Cloud Logging for Composer and set up log-based alerting for critical failures.
- Monitor DAG run duration trends - a gradually increasing runtime often signals data growth that has not been accounted for.

## Output Format

- **DAG purpose**: What does this DAG do and who depends on it?
- **Reliability risks**: Tasks that can fail silently, hang, or produce incorrect results on retry.
- **Scheduling/backfill risks**: Catchup issues, wrong start dates, or backfill unsafety.
- **Recommended changes**: The smallest set of changes to make this DAG production-safe.
- **Validation steps**: How to confirm the changes work correctly before deploying.

## Things to Avoid

- Importing external libraries or running queries at DAG definition time.
- Tasks that are not idempotent - they will create duplicates on retry.
- Missing retries on tasks that call external APIs, BigQuery, or GCS.
- Missing execution timeouts on tasks that query large tables or call slow services.
- Hardcoded secrets, tokens, or credentials anywhere in the DAG file.
- Unclear task dependencies that rely on execution order rather than explicit `>>` or `set_downstream`.
