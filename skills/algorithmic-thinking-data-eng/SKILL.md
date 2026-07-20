---
name: algorithmic-thinking-data-eng
description: Use this skill when the core difficulty of a data-engineering task is algorithmic - deduplication, incremental diff/change detection, distributed sort and shuffle, set reconciliation between source and target, sampling, streaming aggregation, windowing, and reasoning about complexity in terms of bytes scanned and shuffle cost rather than textbook big-O. This is algorithms applied to data pipelines, not LeetCode.
---

# Algorithmic Thinking for Data Engineering

## Purpose

This skill helps Claude Code reason about the algorithmic core of a data-engineering problem and pick an approach whose cost is acceptable at the real data volume. In data engineering, complexity is measured in bytes scanned, rows shuffled, and passes over the data - not just abstract big-O. The best algorithm is the one that meets correctness and latency requirements while moving the least data.

## Problem Areas

- **Deduplication**: Remove duplicate rows by a key, keeping the latest. `ROW_NUMBER()` over a window, or `QUALIFY` in BigQuery, instead of self-joins. Watch for grain - dedup is a statement about the key, not the whole row.
- **Incremental diff / change detection**: Detect inserts, updates, deletes between source and target. Compare on a key + a content hash, or use a watermark for inserts-only sources.
- **Set reconciliation**: Validate that source and target agree - row counts, key-set differences (`EXCEPT`/anti-join), and aggregate checksums. The basis of post-load validation.
- **Distributed sort / shuffle**: The expensive operation in any distributed engine. Reduce shuffle by filtering early, pre-aggregating, and choosing join keys that avoid skew.
- **Sampling**: Estimate distributions or validate logic cheaply with `TABLESAMPLE` or deterministic hash-based sampling, instead of scanning everything.
- **Streaming aggregation / windowing**: Compute running aggregates over tumbling/sliding/session windows with bounded state; handle late and out-of-order events explicitly.
- **Top-N per group**: Rank within partitions and filter - `ROW_NUMBER()`/`RANK()` with `QUALIFY` rather than pulling everything to a worker.

## Reasoning Guidance

**Count the passes over the data.** A solution that scans the table once beats an elegant one that scans it three times, regardless of big-O.

**Push work down to the warehouse.** A set operation expressed in SQL runs on the engine's distributed sort/hash machinery; the same logic in a Python loop pulls the data out and serializes it. Prefer the in-engine version unless the logic genuinely cannot be expressed in SQL.

**Attack shuffle first.** In distributed jobs the dominant cost is usually the shuffle. Filter and pre-aggregate before the join or group-by, and watch for a single hot key that overwhelms one reducer.

**Make change detection content-based when the source lies.** If the source has no reliable updated-at, a hash of the meaningful columns is a robust diff key.

## Review Checklist

- **Grain correctness**: Does the dedup/aggregation operate on the intended grain, or does it silently collapse or fan out rows?
- **Volume cost**: At projected volume, how many bytes are scanned and how much is shuffled? Is that acceptable?
- **Single-pass opportunity**: Could multiple scans be collapsed into one window or one aggregation?
- **Skew**: Is there a hot key that makes a join or group-by pathological?
- **Late/duplicate data**: For streaming, are out-of-order and duplicate events handled, or assumed away?
- **In-engine vs in-worker**: Is data being pulled into a Python process for work the warehouse could do?
- **Validation completeness**: Does reconciliation check counts, key-sets, and aggregates - not just one of them?

## Output Format

- **Algorithmic core**: The real problem (dedup, diff, reconcile, window, top-N) stripped of incidental detail.
- **Recommended approach**: A specific technique - e.g. `QUALIFY ROW_NUMBER() OVER (PARTITION BY key ORDER BY ts DESC) = 1`.
- **Cost at volume**: An estimate of bytes scanned / passes / shuffle at real data size.
- **Why this over alternatives**: The correctness or cost reasons it wins.
- **Minimal implementation path**: The simplest correct version, with a note on how it scales.

## Things to Avoid

- Self-joins for deduplication when a window function does it in one pass.
- Pulling a large table into Python to do a diff or join the warehouse handles natively.
- Ignoring skew - "it works on the sample" hides the hot key that melts production.
- Multi-pass logic where a single window or single aggregation suffices.
- Reconciling on row counts alone - counts can match while values are wrong; add key-set and checksum checks.
- Streaming aggregations with unbounded state - they grow until the job dies.
