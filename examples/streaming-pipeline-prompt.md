# Streaming Pipeline Review Prompt

Use this prompt when you want Claude Code to review or design a streaming data pipeline.

```text
Use the streaming-data-pipelines skill.

Please review this streaming pipeline.

Context:
- Source: [Pub/Sub topic / Kafka topic / Kinesis stream]
- Consumer: [Dataflow job / Python subscriber / Cloud Run service]
- Destination: [BigQuery table / GCS / database]
- Latency requirement: [sub-minute / 5 min / 15 min]
- Expected throughput: [events per second / per minute]
- Known issue: [duplicate rows, late data dropped, consumer lag, schema changes, cost spike, etc.]
- Current monitoring: [what alerts or dashboards exist]

Pipeline code or architecture description:
[paste code or describe the design here]

Review for:
1. Latency justification: does streaming actually meet a requirement that batch cannot?
2. Idempotency: can messages be processed twice without creating duplicates?
3. Dead-letter handling: are unprocessable messages routed to a DLQ?
4. Late data: is there an allowed lateness policy? Is late data logged or silently dropped?
5. Backlog monitoring: is there an alert on consumer lag or oldest unacked message age?
6. Cost: is the streaming insert / write strategy appropriate for the expected volume?
7. Schema evolution: what happens when the upstream event schema changes?

Please identify the root cause of any issue, suggest the smallest safe fix, and include validation steps.
```
