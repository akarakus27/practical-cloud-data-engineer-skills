---
name: streaming-data-pipelines
description: Use this skill when designing, reviewing, or debugging streaming data pipelines - including Pub/Sub consumers, Kafka consumers, Dataflow streaming jobs, event-driven ingestion, windowed aggregations, late data handling, checkpointing, and real-time BigQuery writes. Also use when deciding between streaming and batch for a given latency requirement.
---

# Streaming Data Pipelines

## Purpose

This skill helps Claude Code design and review streaming data pipelines. Streaming systems are operationally more complex and more expensive than batch pipelines for the same data volume. The first question is always: does the business requirement actually justify streaming? If hourly batch meets the latency need, use hourly batch.

When streaming is justified, the dominant failure modes are: duplicate data, late data that is silently dropped, unbounded memory from large state windows, and pipelines that fall behind without alerting.

## Before Choosing Streaming

Ask these questions first:

- What is the actual latency requirement? Sub-minute, 5 minutes, 30 minutes, hourly?
- Does the source system emit events in real time, or would a watermark-based batch extract work?
- Is this a new requirement, or replacing an existing pipeline?
- What is the expected event volume? Events per second, per minute, per hour?
- Does the pipeline need stateful aggregations (session windows, joins across streams)?
- What happens during a pipeline outage - can events be replayed from the source?
- Is the team equipped to operate a streaming system (monitoring, backpressure, lag alerting)?

**Prefer batch when:** latency requirement is ≥ 15 minutes, source is file-based, backfill is frequent, team is small.

**Choose streaming when:** latency requirement is < 5 minutes, source produces real-time events, stateful time-window aggregations are needed, and the team can operate it.

## Pub/Sub on GCP - Design Rules

- **At-least-once delivery is guaranteed.** Every consumer must be idempotent. Duplicate messages are not a bug - they are a delivery guarantee.
- **Use message attributes or payload fields as idempotency keys**, not message IDs alone (message IDs change on retry via dead-letter).
- **Set message retention and subscription ack deadline** explicitly. Default ack deadline (10s) is too short for slow consumers.
- **Use dead-letter topics for unprocessable messages.** A message that always fails will block a subscription and consume re-delivery quota. Route to DLQ after N failures (recommended: 5).
- **Filter subscriptions by attribute** when multiple consumers need different subsets of the same topic.
- **Monitor oldest unacked message age.** If this grows, the consumer is falling behind. Alert before it breaches the subscription retention window.

## Dataflow Streaming - Design Rules

- **Use watermarks and allowed lateness explicitly.** Dataflow uses event time by default. Define allowed lateness for windows, or late data will be silently dropped.
- **Choose the right window type:**
  - Fixed (tumbling): non-overlapping equal-length windows. Simple, most common.
  - Sliding: overlapping windows. Higher CPU and memory cost.
  - Session: gap-based, dynamic length. High state overhead - use only when session semantics are required.
- **Enable Streaming Engine** for managed state and improved autoscaling. Do not manage state manually unless necessary.
- **Set worker autoscaling bounds.** Unbounded autoscaling on a traffic spike will exhaust quota and drive up cost.
- **Use `BigQueryIO.writeTableRows()` with `STREAMING_INSERTS` for low-latency writes** or `FILE_LOADS` for higher-throughput, cost-efficient writes (with ~90s latency).
- **Monitor backlog bytes and data freshness** in Cloud Monitoring. A growing backlog with healthy workers means the pipeline is undersized.

## Late Data Handling

Late data is unavoidable in streaming systems. Define a policy before building:

| Strategy | When to use |
|---|---|
| **Drop late data** | Latency SLA is strict, late corrections are not needed |
| **Allowed lateness window** | Late data within N minutes/hours is acceptable and should be included |
| **Reprocessing trigger** | Emit corrected aggregates when late data arrives within a window |
| **Append late records with a flag** | Downstream consumers handle corrections themselves |

Always log late data: how many events, how late, and from which source. Silent drops are invisible problems.

## Checkpointing and Exactly-Once Semantics

True exactly-once delivery does not exist at the messaging layer - it exists at the destination layer. Design for idempotency at the write:

- **BigQuery:** Use `insertId` for streaming inserts (deduplicates within a ~1-minute window). For longer windows, use upsert with a unique key via batch writes.
- **GCS:** Write to a deterministic path based on event time and a job/window identifier. A retry writes to the same path.
- **Databases:** Use upsert (ON CONFLICT DO UPDATE) keyed on the business/event identifier.

For Dataflow: use the `Reshuffle` transform to create checkpoints and prevent re-computation of upstream steps on failure.

## Streaming Pipeline Checklist

- **Latency requirement confirmed**: Is streaming actually needed, or will batch work?
- **Idempotency**: Can the consumer process each message twice without producing duplicates?
- **Dead-letter topic**: Is there a DLQ for poison messages, and is it monitored?
- **Ack deadline**: Is the Pub/Sub ack deadline long enough for the consumer's processing time?
- **Watermark and allowed lateness**: Are these defined explicitly in Dataflow?
- **Window type**: Is the window type (fixed, sliding, session) appropriate for the aggregation?
- **Autoscaling bounds**: Are min/max worker counts set appropriately?
- **Backlog monitoring**: Is there an alert on subscription backlog age or Dataflow data freshness?
- **Late data policy**: Is there a documented and implemented policy for late-arriving events?
- **Schema evolution**: What happens if the upstream event schema adds or removes fields?
- **Replay capability**: If the pipeline falls behind or fails, can events be replayed from the source?
- **Cost estimate**: What is the expected cost at current and projected event volume?

## Output Format

- **Latency justification**: Why is streaming needed here vs batch?
- **Delivery model**: Which messaging system, what delivery guarantee, what idempotency key?
- **Window and late data design**: Window type, allowed lateness, and late data policy.
- **Write strategy**: How are results written to the destination? What prevents duplicates?
- **Monitoring**: What metrics indicate the pipeline is healthy vs falling behind?
- **Risks**: Duplicate data, late data drops, state growth, cost spikes, schema breaks.
- **Recommended changes**: Smallest set of changes to address the identified risks.

## Things to Avoid

- Choosing streaming to satisfy a latency requirement that 15-minute batch would meet.
- Assuming exactly-once delivery from the messaging layer - design for idempotency instead.
- Not setting allowed lateness in Dataflow window operations - late data will be silently dropped.
- Using unbounded autoscaling without worker count limits on variable-traffic topics.
- Writing to BigQuery with streaming inserts for high-volume pipelines where FILE_LOADS would be 10-50x cheaper.
- Building session windows without understanding the memory and state overhead.
- Operating a streaming pipeline without a backlog age alert - silent lag is a production incident waiting to happen.
