---
name: pipeline-design-patterns
description: Use this skill when designing or reviewing the structural patterns of a data pipeline - idempotency, watermarking, dead-letter handling, fan-out/fan-in, medallion/layered modeling, backfill-safe writes, retry/circuit-breaker, outbox, and orchestration patterns. This is the design-patterns skill applied to batch and streaming data pipelines, not generic GoF object patterns.
---

# Pipeline Design Patterns

## Purpose

This skill helps Claude Code recognize and apply proven structural patterns to data pipelines. A design pattern is only worth introducing when it solves a real failure mode the pipeline will hit in production - silent duplicates, non-replayable runs, partial failures, or unbounded retries. The goal is the simplest pattern that makes the pipeline correct and recoverable, not a catalog of patterns for their own sake.

## Pattern Catalog

- **Idempotent write**: Re-running the same load produces the same result. Implemented with deterministic partition replacement (`WRITE_TRUNCATE` of a single partition), `MERGE` on a natural key, or delete-by-batch-id then insert. The default expectation for every batch job.
- **Watermark / high-water-mark extraction**: Track the last processed timestamp or id; extract only rows beyond it. Store the watermark transactionally with the load, never before it.
- **Medallion / layered modeling (raw -> staging -> mart)**: Land raw immutable data first, transform in clearly separated layers. Each layer is reproducible from the one below it.
- **Dead-letter pattern**: Rows or messages that fail validation or parsing are routed to a quarantine table/topic instead of failing the whole batch. The pipeline stays up; bad data is inspected separately.
- **Fan-out / fan-in**: Split work into independent parallel units (per-partition, per-table, per-shard) then join results. Increases throughput; requires a barrier/join step before downstream consumers.
- **Outbox pattern**: When a pipeline must update a store and emit an event atomically, write the event to an outbox table in the same transaction and relay it asynchronously. Avoids dual-write inconsistency.
- **Backfill-safe write**: The same code path serves both daily incremental runs and historical backfills, parameterized by date range, with no special-case logic.
- **Retry with backoff + circuit breaker**: Transient failures retry with exponential backoff and a cap; repeated failures trip a breaker so the pipeline fails fast instead of hammering a dead dependency.
- **Checkpoint / resumable run**: Long jobs record progress so a restart resumes from the last checkpoint rather than from zero.

## When to Apply Which Pattern

**Apply idempotent write when:** the job can run more than once for the same logical period - which is always, because retries and backfills exist.

**Apply watermark extraction when:** the source supports an ordered, monotonic column (timestamp, id) and full reloads are too expensive.

**Apply dead-letter when:** a single malformed row should not fail an otherwise-good batch, and you need to inspect rejects without blocking delivery.

**Apply outbox when:** correctness depends on a state change and an event both happening or neither happening.

**Apply fan-out/fan-in when:** throughput is bound by a single serial step and the work partitions cleanly.

## Review Checklist

- **Idempotency**: Does re-running the job for the same period leave the target identical? If not, this is the first thing to fix.
- **Replayability**: Can any historical period be reprocessed from raw without manual surgery?
- **Partial failure**: When one unit fails mid-batch, what is the state of the target - all, nothing, or a torn write?
- **Watermark safety**: Is the watermark committed only after the load succeeds, so a crash cannot skip data?
- **Bad-row handling**: Does one bad record fail the batch, or is it quarantined?
- **Retry bounds**: Are retries capped, with backoff, and is there a breaker for persistent failures?
- **Ordering assumptions**: Does any pattern silently assume in-order delivery the source does not guarantee?

## Output Format

- **Failure mode being solved**: The concrete production problem (duplicates, skipped data, torn writes) the pattern addresses.
- **Recommended pattern**: A specific named pattern, with the exact mechanism (e.g. partition replacement on `event_date`).
- **Why this over alternatives**: Two or three reasons it fits the source/target constraints.
- **Tradeoffs**: Added complexity or latency the pattern introduces.
- **Minimal implementation path**: The smallest change that makes the pipeline correct and recoverable.

## Things to Avoid

- Adding patterns speculatively - introduce a dead-letter or outbox only when the failure mode is real.
- Append-only loads with no dedup or merge key - the most common source of silent duplicates.
- Committing the watermark before the load completes - a crash then skips data permanently.
- Treating backfill as a separate, hand-written code path - it drifts from the incremental path and rots.
- Unbounded retries without a breaker - turns a transient outage into a self-inflicted outage.
- Fan-out without a fan-in barrier - downstream consumers read half-finished results.
