---
name: systematic-pipeline-debugging
description: Use this skill when a data pipeline has failed or produced wrong output and you need to find the root cause methodically instead of guessing - failed or stuck Airflow/Composer DAGs, BigQuery/Dataform/dbt job errors, loads that ran "green" but produced wrong numbers, failed reconciliation or assertions, duplicated or missing rows, and freshness/lateness incidents. This is root-cause debugging for data pipelines. Distinct from data-observability (which detects that something broke) and gcp-sre-reliability (service uptime and incident response/runbooks).
---

# Systematic Pipeline Debugging

## Purpose

This skill helps Claude Code find the root cause of a data-pipeline failure methodically rather
than by trial and error. Random "try a fix and rerun" wastes the most expensive resource in a data
incident - a correct, trusted dataset - and often masks the real cause. The goal is the smallest
change that fixes the actual root cause and a check that proves it, not a patch that makes the red
light turn green.

The hardest data bugs are the **silent** ones: the job succeeded, the dashboard updated, and the
numbers are wrong. A skill that only handles crashes misses these. Treat "ran green but wrong" as a
first-class failure mode.

## The debugging loop

1. **Reproduce and bound it.** Pin the exact failing run: DAG run id, logical/execution date,
   partition, table, query job id. Can it be reproduced on demand (rerun the task, replay the
   partition), or was it transient? A bug you cannot reproduce, you cannot confirm fixed.
2. **Read the actual error, fully.** The real cause is usually in the *first* error, not the last
   line. For stack traces, multi-task DAGs, and SQL errors, find the originating failure, not the
   downstream symptom it triggered.
3. **Form one hypothesis at a time.** State what you believe is wrong and what you'd expect to see
   if it were true. One variable per test. Changing three things and rerunning tells you nothing.
4. **Bisect the pipeline.** Find the last stage where the data was correct and the first where it
   was wrong; the bug is between them. Use raw/landing as ground truth and walk forward through
   staging → core → mart.
5. **Confirm the cause, then fix the smallest thing.** Prove the hypothesis with a query or a
   targeted rerun before changing code. Fix the root cause, not the symptom.
6. **Prove it and prevent recurrence.** Re-run and verify against an expected value. Add the check
   (assertion / reconciliation / test) that would have caught it, so it cannot recur silently.

## Where data-pipeline bugs actually live

- **Grain / fan-out**: a join multiplied rows; totals are inflated. Check row counts before and
  after each join; verify the join key is unique on the side you assumed.
- **Non-idempotent write**: `WRITE_APPEND` or a retried task double-counted on the overlap/retry.
  Symptom: numbers grew on a rerun. The fix is partition-replace or a merge key.
- **Watermark / late data**: rows arrived after the high-water-mark moved, so they were skipped.
  Symptom: a slow, permanent undercount. Check the watermark commit ordering.
- **Timezone / date boundary**: `ds` vs source local time vs UTC; a day's data lands in the wrong
  partition or is double/zero-counted at the boundary.
- **Type / precision / encoding**: `MONEY/DECIMAL → FLOAT` rounding; `NULL` vs empty string;
  mojibake on non-ASCII text (e.g. Turkish `ç ş ğ İ ı`). Counts tie while values drift.
- **Schema drift**: source added/renamed/reordered a column; an autodetect or positional load
  silently mapped the wrong field.
- **Dirty reads**: `NOLOCK`/`READ UNCOMMITTED` extraction pulled uncommitted or torn rows.
- **Stale upstream / ordering**: a fact promoted before its dimension (SCD2) was ready, so keys
  didn't resolve. Check the dependency order, not just that each task succeeded.
- **Orchestration, not data**: retries exhausted, pool/quota exhaustion, a sensor that never
  fired, parse-time work, or a task that "succeeded" without doing anything.

## Triage by symptom

- **Wrong numbers, job green** → bisect raw→mart; suspect grain/fan-out, idempotency, timezone,
  precision. Start by comparing aggregates at each layer.
- **Duplicated rows** → non-idempotent write or a fan-out join. Check the load pattern first.
- **Missing rows** → watermark/late data, a too-narrow filter, or a partition that never loaded.
- **Reconciliation/assertion red** → trust the assertion; find which column/grain/aggregate
  diverged, source vs target, before touching the assertion.
- **DAG failed/stuck** → read the first failing task's logs; separate code error from
  infra/quota/retry exhaustion from an upstream that never produced data.
- **Slow / cost spike** → a partition/cluster pruning regression or an accidental full scan; check
  the query plan and bytes billed, not the SQL text alone.

## Output Format

- **Symptom**: The observed failure, with the exact run id / date / partition / job id.
- **Reproduction**: How to trigger it on demand (or why it was transient).
- **Root cause**: The confirmed cause, with the query or log evidence that proves it - not a guess.
- **Minimal fix**: The smallest change that addresses the root cause.
- **Proof**: The re-run result and the expected-vs-actual check that confirms the fix.
- **Prevention**: The assertion, reconciliation, or test added so it cannot recur silently.

## Things to Avoid

- Rerunning with a tweak before forming and confirming a hypothesis - that is guessing, not debugging.
- "Fixing" a red assertion by loosening the assertion instead of fixing the data.
- Reading only the last error line and missing the originating failure higher up.
- Changing several things at once so you can't tell what actually fixed it.
- Treating "job succeeded" as "data correct" - the silent wrong-number bug is the dangerous one.
- Patching the symptom (e.g. a dedup at the end) without finding why duplicates appeared.
- Closing the incident without adding the check that would have caught it - guaranteeing a repeat.
- Backfilling or truncating the trusted target before you understand the cause and can prove the fix.
