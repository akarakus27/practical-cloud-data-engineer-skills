---
name: gcp-cost-optimization
description: Use this skill when reviewing or optimizing Google Cloud data platform costs, especially BigQuery query costs, storage costs, Dataflow costs, Composer costs, GCS lifecycle, reservations, slots, and cloud data pipeline efficiency.
---

# GCP Cost Optimization

## Purpose

This skill helps Claude Code identify practical GCP cost optimization opportunities for data platforms. The goal is to find real savings without breaking correctness, reliability, or team productivity. Always confirm the cost driver before recommending a fix.

## BigQuery Cost Checklist

- **Bytes scanned**: What is the estimated bytes scanned per query run? Is it growing over time?
- **Partition pruning**: Are partition filters applied directly on the partition column without wrapping functions?
- **Clustering**: Are clustering columns used in filters or joins on frequently-run queries?
- **SELECT \***: Are queries selecting all columns when only a subset is needed?
- **Wildcard tables**: Are suffix filters tight enough to avoid scanning unnecessary date shards?
- **Materialization**: Would materializing an intermediate result reduce repeated scans across scheduled queries?
- **Incremental processing**: Are large recurring queries scanning the full table daily when only new rows are needed?
- **Table expiration**: Are temporary, staging, or test tables set to expire automatically?
- **Long-term storage**: Are infrequently-accessed tables in long-term storage pricing (90-day rule)?
- **Slot usage**: Are there queries consuming disproportionate slot-hours at peak times?
- **Scheduled queries**: Are there high-cost scheduled queries that run more frequently than the use case requires?
- **BI dashboards**: Are Looker or Data Studio dashboards triggering expensive full-table scans on every load?

## Dataflow Cost Checklist

- **Worker type**: Is the worker machine type appropriate for the job's memory and CPU profile?
- **Autoscaling**: Is autoscaling enabled for batch jobs? Is the min/max worker range appropriate?
- **Streaming vs batch**: Is a streaming pipeline running continuously for a use case that batch would serve adequately?
- **Shuffle**: Is Dataflow Shuffle enabled for batch pipelines to reduce worker-to-worker network cost?
- **Job duration**: Are jobs completing in expected time, or are there jobs that run far longer than expected?
- **Stuck jobs**: Are there any jobs that appear to be running indefinitely without progress?
- **Always-on jobs**: Are streaming jobs processing near-zero events but still running 24/7?

## Composer Cost Checklist

- **Environment sizing**: Is the Composer environment oversized for the actual DAG count and task concurrency?
- **DAG efficiency**: Are there DAGs that run frequently but do very little work per run?
- **Worker usage**: Is average worker utilization measured? Idle workers are paid-for waste.
- **Unnecessary polling**: Are any DAGs using sensors that poll every few seconds when minute-level polling would be sufficient?
- **Logging volume**: Is verbose task logging generating significant Cloud Logging ingestion costs?

## GCS Cost Checklist

- **Lifecycle policies**: Are objects in intermediate or temporary buckets set to auto-delete after a defined period?
- **Storage class**: Are infrequently-accessed objects in Standard storage when Nearline or Coldline would be more cost-effective?
- **Retention**: Are there large datasets retained indefinitely without a defined retention policy?
- **Duplicate files**: Are pipelines writing multiple copies of the same data across buckets without a clear reason?
- **Temporary files**: Are pipeline intermediate files cleaned up after job completion?

## Output Format

- **Cost driver**: What is generating the most significant spend?
- **Evidence to check**: Where in Cloud Billing, INFORMATION_SCHEMA, or Cloud Monitoring to confirm the cost driver.
- **Recommended optimization**: The specific change - a partition filter, a lifecycle policy, an autoscaling config.
- **Risk**: What could break or change in behavior if this optimization is applied?
- **Expected impact**: Rough estimate of cost reduction - order of magnitude is fine if exact figures are unavailable.
- **Validation method**: How to confirm the optimization is working and has not degraded quality or reliability.

## Things to Avoid

- Applying cost optimizations that change query results or table contents without explicit confirmation.
- Deleting data or shortening retention without reviewing whether it is needed for compliance or backfill.
- Changing service architecture (e.g., moving from streaming to batch) without analyzing operational and reliability impact.
- Focusing optimization effort on small costs while ignoring the largest cost driver.
- Recommending reservations or flat-rate pricing without understanding actual slot usage patterns first.
