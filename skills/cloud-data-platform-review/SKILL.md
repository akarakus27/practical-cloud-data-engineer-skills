---
name: cloud-data-platform-review
description: Use this skill when reviewing a cloud data platform design, including ingestion, storage, transformation, orchestration, serving, governance, IAM, monitoring, reliability, scalability, and cost.
---

# Cloud Data Platform Review

## Purpose

This skill reviews cloud data platform designs from a practical engineering perspective. The goal is to identify gaps in reliability, governance, observability, and cost before they become incidents, not to recommend a more complex architecture than the team needs.

## Review Areas

- **Ingestion**: How does data arrive? Batch, streaming, CDC, file drop, API pull?
- **Storage**: Where is raw data stored? Is it versioned, partitioned, and retained appropriately?
- **Transformation**: Where and how is data transformed? SQL, Python, Dataflow, Dataform?
- **Orchestration**: What manages pipeline scheduling, retries, and dependencies?
- **Serving layer**: How do consumers access data - direct BigQuery, views, materialized views, BI tools?
- **Governance**: Is there a data catalog? Is data ownership defined? Is lineage tracked?
- **IAM**: Is access controlled at the appropriate granularity? Is least privilege applied?
- **Security**: Is sensitive data masked or encrypted? Are audit logs enabled?
- **Observability**: Are pipeline failures, data quality issues, and latency monitored and alerted?
- **Reliability**: Are there retries, failure callbacks, and on-call runbooks?
- **Scalability**: Does the architecture handle projected data growth without redesign?
- **Cost**: Are there known cost controls - table expiration, lifecycle policies, query optimization?
- **Disaster recovery**: Is there a documented recovery path if the warehouse or a critical pipeline fails?

## GCP-Oriented Services

Practical considerations for common GCP data platform components:

- **BigQuery**: Primary analytical warehouse. Cost scales with bytes scanned - partition and cluster tables, enforce partition filters.
- **Dataform**: SQL transformation layer on BigQuery. Use ref(), define assertions, manage incremental models carefully.
- **Dataflow**: Managed Apache Beam for complex batch or streaming ETL. Justified by complexity or volume - do not default to it for simple jobs.
- **Pub/Sub**: Managed message queue for event-driven ingestion. At-least-once delivery - consumers must handle duplicates.
- **Cloud Storage**: Object storage for raw data landing, file exports, and pipeline intermediates. Apply lifecycle policies.
- **Composer**: Managed Airflow for orchestration. Separation of orchestration and compute. Keep DAG files lightweight.
- **Cloud Run / Cloud Functions**: Lightweight compute for simple ingestion jobs, API extractors, or event-triggered pipelines. Simpler and cheaper than Dataflow for small workloads.
- **Dataplex**: Data governance, cataloging, and quality management layer over BigQuery and GCS.
- **Looker / BI tools**: Serving layer. Query patterns here often drive the most expensive BigQuery scans - cache, aggregate, and materialize where justified.

## Review Checklist

- **Data flow clarity**: Can the data path from source to serving be traced step by step?
- **Ownership**: Is there a clear owner for each pipeline, table, and dataset?
- **SLAs**: Are freshness and availability SLAs defined for business-critical tables?
- **Failure modes**: What happens when each component fails? Is the failure contained or cascading?
- **Retries**: Are transient failures retried automatically at the pipeline and task level?
- **Backfills**: Can historical data be reprocessed cleanly without manual intervention?
- **Schema evolution**: How are breaking schema changes in source systems handled?
- **Access control**: Are production tables protected from accidental writes by analysts or developers?
- **Auditability**: Is there a log of who ran what and when?
- **Cost controls**: Are table expiration, lifecycle policies, and query optimization in place?
- **Monitoring and alerting**: Are pipeline failures, data quality failures, and freshness violations alerted to the right people?

## Output Format

- **Current architecture summary**: A brief description of the ingestion, transformation, orchestration, and serving layers as they exist today.
- **Strengths**: What is working well and should be preserved.
- **Risks**: Specific gaps in reliability, governance, observability, or cost that could cause incidents.
- **Missing pieces**: Components or practices that are absent and should be added.
- **Recommended improvements**: A specific, prioritized list - not a general wish list.
- **Prioritized roadmap**: Which improvements to address first based on risk and effort.

## Things to Avoid

- Recommending a more complex architecture than the team needs or can operate.
- Designing without an ownership model - ungoverned data platforms degrade quickly.
- Accepting a platform with no monitoring or alerting as production-ready.
- Ignoring cost controls on a growing platform - costs compound over time.
- Adding a data quality layer as an afterthought - it belongs in the design from the start.
- Distributing systems unnecessarily - most data platforms are better served by fewer, well-understood components.
