---
name: python-etl-pipeline
description: Use this skill when reviewing, creating, or refactoring Python ETL/ELT pipelines, data ingestion scripts, API extraction jobs, pandas transformations, database loads, and production data automation scripts.
---

# Python ETL Pipeline

## Purpose

This skill helps Claude Code write and review practical, maintainable Python data pipelines. A good pipeline loads correctly every time, handles failure explicitly, can be safely retried, and does not surprise the engineer on-call at midnight.

## Python Pipeline Principles

- **Small functions.** Each function should do one thing: extract, transform, validate, or load - not all four.
- **Clear extract / transform / load separation.** Mixing concerns makes testing and debugging much harder.
- **Avoid unnecessary classes.** A module of functions is often enough. Only use classes when managing state that needs to be shared across multiple steps.
- **Configuration separate from logic.** Table names, bucket paths, project IDs, and thresholds belong in config, not buried in function bodies.
- **Log with structure, not strings.** Structured key-value logs are queryable in Cloud Logging and Datadog. String interpolation is not.
- **Handle errors explicitly.** Catch specific exceptions. Log the context - table name, run date, row count - not just the error message.
- **Preserve idempotency.** Running the pipeline twice for the same date should produce the same result, not double the rows.
- **Validate schemas.** Check column names and types before writing to BigQuery. Schema drift at load time is harder to recover from than a validation error before load.
- **Process data in chunks or streams.** Do not load millions of rows into a pandas DataFrame in one shot without a reason.
- **Keep secrets out of code.** Use Secret Manager, environment variables, or Airflow connections. Never hardcode API keys, passwords, or service account credentials.

## Checklist

- **Input validation**: Are source records checked for required fields before transformation?
- **Output validation**: Are row counts and key columns checked after load?
- **Row count checks**: Is the loaded row count compared to the extracted row count?
- **Duplicate checks**: Can the pipeline produce duplicate rows if run twice?
- **Null checks**: Are null values in key columns caught before they reach the target table?
- **API pagination**: Does the extractor handle all pages, not just the first?
- **Retry behavior**: If the job fails partway through, what happens when it reruns?
- **Rate limits**: Does the extractor respect API rate limits and handle 429 responses?
- **Chunking**: Are large result sets processed in chunks to avoid memory errors?
- **Database transaction handling**: Are partial writes possible? Is there a rollback or cleanup path?
- **File naming**: Are output files named with run date and partition to avoid overwriting previous runs?
- **Date parameters**: Are run dates passed as parameters, not derived from `datetime.now()` at runtime?

## Pandas Checklist

- **Chained assignment**: Avoid `df['col'] = df['col'].apply(...)` on a slice - use `.copy()` or `.loc`.
- **Merge cardinality**: Check `.merge()` results - unexpected row counts mean the join keys have duplicates or nulls.
- **Null key handling**: `NaN` in a join key will silently drop or duplicate rows depending on merge type.
- **Date parsing**: Confirm date columns are parsed as datetime, not object/string, before date math.
- **Timezone handling**: Normalize timezones explicitly. Mixing naive and aware datetimes causes errors or silent bugs.
- **Memory usage**: Check DataFrame size in memory for large inputs. Streaming or chunking is safer.
- **Data type conversions**: Check that int/float/string conversions do not silently introduce nulls or precision loss.

## Output Format

- **Pipeline purpose**: What does this pipeline load and where does it come from?
- **Current risks**: Idempotency, schema, memory, error handling, and secret management issues.
- **Minimal refactor plan**: The smallest set of changes that makes this pipeline production-safe.
- **Code changes**: Specific function or block changes, not full rewrites unless necessary.
- **Validation checks**: Row count, duplicate check, schema assertion, or reconciliation query.
- **Operational notes**: What to monitor, what the retry behavior should be, and what a failure alert should include.

## Things to Avoid

- Building class hierarchies for pipelines that would be cleaner as a set of functions.
- Using broad `except Exception` blocks that swallow context and hide the actual failure.
- Loading entire large datasets into memory when chunked reads or BigQuery Storage API streaming is available.
- Hardcoding credentials, API keys, or connection strings anywhere in the codebase.
- Silent failures - a pipeline that exits with code 0 but loaded zero rows is a bug, not a success.
- Using `print()` in production pipelines - use structured logging instead.
