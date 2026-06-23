---
name: dbt-analytics-engineering
description: Use this skill when reviewing, creating, or refactoring dbt models, sources, tests, macros, seeds, snapshots, exposures, or dbt project configuration. Also use when debugging dbt build failures, designing incremental models, writing dbt tests, or working with dbt Mesh multi-project setups.
---

# dbt Analytics Engineering

## Purpose

This skill helps Claude Code work safely and effectively with dbt (data build tool) projects. dbt manages SQL-based transformations in data warehouses - mistakes here break downstream models, dashboards, and data products. The minimum safe workflow is: read the project structure first, make the change, run `dbt build --select <model>`, and confirm the output before declaring done.

## Core dbt Rules

- **Read the project before touching it.** Check `dbt_project.yml`, `profiles.yml`, and existing model conventions before adding or changing anything.
- **Prefer `ref()` and `source()` over hardcoded identifiers.** Hardcoded `schema.table` strings break across environments, skip lineage tracking, and are fragile to renames.
- **Never change a model's materialization silently.** Switching from `table` to `view` or `incremental` has downstream consequences. Flag and confirm first.
- **Match existing naming conventions.** If the project uses `stg_`, `int_`, `fct_`, `dim_` prefixes, preserve them. If it uses snake_case columns, stay snake_case.
- **Do not rename models without updating all downstream refs.** A renamed model breaks every model that `ref()`s it.
- **Add tests to every new model.** At minimum: `not_null` and `unique` on the primary key.
- **Prefer `dbt build` over `dbt run`.** `dbt build` runs models and tests together and fails fast on test failures.
- **After making changes, verify with `dbt build --select <model>`** before declaring done.

## Model Review Checklist

- **Source definition**: Is the source declared in a `sources:` YAML block? Is freshness configured?
- **Staging layer**: Does the model start from a clean `stg_` layer that renames and casts columns? Or does it query raw tables directly?
- **Grain**: What does one row represent? Is it stated or derivable from the model?
- **ref() and source()**: Are all upstream dependencies declared via `ref()` or `source()`?
- **Materialization**: Is the materialization (view/table/incremental/ephemeral) appropriate for the use case and query frequency?
- **Incremental logic**: If incremental, is there a filter on a reliable watermark column? Is `unique_key` defined? Is the merge strategy correct?
- **Column naming**: Are columns named clearly and consistently with the rest of the project?
- **Column documentation**: Are columns described in the YAML schema file?
- **Tests**: Are `not_null`, `unique`, `accepted_values`, and relationship tests in place for key columns?
- **Exposures**: If this model feeds a dashboard or downstream system, is an exposure defined?
- **Tags and meta**: Are models tagged correctly for selective runs (e.g., `+tag:daily`)?

## Incremental Model Checklist

- Is `unique_key` defined and set to the correct grain identifier?
- Is the incremental filter on a column that reliably identifies new or updated records?
- What happens when `--full-refresh` is run? Is it safe and documented?
- Does the filter window account for late-arriving data?
- Can the source produce duplicates that would survive the merge?
- Is the `incremental_strategy` appropriate for the warehouse (merge, insert_overwrite, append)?

## dbt Test Checklist

- Does every model with a primary key have `unique` and `not_null` tests on that key?
- Are `accepted_values` tests in place for status or category columns that have a fixed domain?
- Are `relationships` tests in place for foreign keys that should resolve to another model?
- Are custom generic tests or singular tests needed for business logic that built-in tests cannot cover?
- Are tests tagged or configured to run on a schedule appropriate to their severity?

## Debugging Workflow

When a `dbt build` fails:

1. Read the full error message - do not guess.
2. Identify whether the failure is a **compilation error** (SQL syntax, missing ref), a **runtime error** (query failed in the warehouse), or a **test failure** (data assertion failed).
3. For compilation errors: check the `ref()` path, YAML indentation, and macro syntax.
4. For runtime errors: run the compiled SQL directly in the warehouse to reproduce and isolate.
5. For test failures: query the failing rows - understand whether the data is actually wrong or the test threshold is wrong.
6. If the build fails three times with the same approach, stop and reassess the approach - do not keep retrying the same fix.

## Output Format

- **Model purpose**: What does this model produce and who or what consumes it?
- **Upstream dependencies**: Which sources or models does it depend on?
- **Materialization and grain**: How is it materialized, and what is one row?
- **Risks**: What could go wrong - wrong grain, missing tests, unsafe incremental logic, breaking downstream?
- **Recommended change**: The smallest safe change. State what files change and why.
- **Validation**: The `dbt build --select` command to run, and any manual check in the warehouse.
- **Missing tests**: Which tests should be added?

## Things to Avoid

- Running `dbt run` without following up with `dbt test` - use `dbt build` instead.
- Silently changing a model's grain or materialization.
- Adding models without any tests on the primary key.
- Hardcoding warehouse, schema, or table names instead of using `ref()` or `source()`.
- Using `SELECT *` in dbt models - list columns explicitly.
- Copying logic from raw tables instead of staging through the `stg_` layer.
- Writing macros for one-time logic - macros are for reusable patterns only.
- Ignoring the existing project conventions (naming, tagging, folder structure).
