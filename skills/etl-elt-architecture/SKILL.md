---
name: etl-elt-architecture
description: Use this skill when designing or reviewing ETL, ELT, batch, streaming, CDC, data lake, data warehouse, or lakehouse architecture decisions for practical production data systems.
---

# ETL / ELT Architecture

## Purpose

This skill helps Claude Code make practical architecture recommendations for data pipelines. The best architecture is the simplest one that meets the actual requirements - not the most sophisticated one that could theoretically handle future scale.

## Decision Areas

- **ETL vs ELT**: Where does transformation happen - before or after loading?
- **Batch vs streaming**: Does the use case require real-time data or is daily/hourly batch sufficient?
- **CDC vs scheduled extraction**: Is change data capture needed, or can a watermark-based extract work?
- **Warehouse vs lake vs lakehouse**: What is the primary query and governance pattern?
- **Orchestration**: How are pipeline dependencies, retries, and scheduling managed?
- **Transformation location**: SQL in the warehouse, Python in Dataflow, or a combination?
- **Data quality location**: Validated at ingestion, at transformation, at serving, or all three?
- **Serving layer**: Direct BigQuery queries, semantic layer, materialized views, or external BI tool?
- **Monitoring**: How will pipeline failures, data quality issues, and latency regressions be detected?

## ETL vs ELT Guidance

**Prefer ELT when:**
- The destination is a scalable analytical warehouse (BigQuery, Snowflake, Redshift).
- Transformations are primarily SQL-expressible.
- Compute is cheaper in the warehouse than in a separate processing layer.
- Raw data needs to be preserved for audit or reprocessing.
- The team is more comfortable with SQL than with distributed processing frameworks.

**Prefer ETL when:**
- The destination system cannot handle raw or unfiltered data (size, schema constraints, compliance).
- Transformations require complex logic that SQL handles poorly (ML inference, binary parsing, complex string manipulation).
- The source data must be filtered or masked before it enters any cloud storage for compliance reasons.
- The target system is a transactional database, not an analytical warehouse.

## Batch vs Streaming Guidance

**Prefer batch when:**
- The business question is answered with daily, hourly, or near-hourly data.
- Source systems produce data in files or scheduled database exports.
- The cost and complexity of streaming infrastructure is not justified by the latency requirement.
- Backfill and historical reprocessing are important and must be simple.

**Prefer streaming when:**
- The business requires sub-minute or minute-level data freshness.
- The source system emits events in real time (Pub/Sub, Kafka, Kinesis).
- Stateful aggregations over time windows are needed.
- Accepting the higher operational complexity and cost is justified by the latency requirement.

Streaming is not always faster to build or cheaper to run. Confirm the latency requirement before committing to streaming.

## Architecture Review Checklist

- **Business requirement**: What latency, freshness, and data quality does the business actually need?
- **Latency need**: Is real-time, near-real-time, hourly, or daily acceptable?
- **Source system limitations**: What can the source system support - bulk export, CDC, API polling?
- **Data volume**: What is the current and projected data volume? Does the proposed architecture handle it?
- **Transformation complexity**: Is SQL sufficient, or is distributed processing needed?
- **Cost**: What is the estimated operational cost at current and projected volume?
- **Team skill**: Can the team operate this architecture without significant new tooling investment?
- **Failure recovery**: What happens when the pipeline fails? How is data reprocessed?
- **Backfill**: Can historical data be reloaded cleanly without manual intervention?
- **Governance**: Who owns the data? Are access controls and lineage tracked?
- **Security**: Is sensitive data masked, encrypted, or access-controlled appropriately?

## Output Format

- **Requirement summary**: What is the actual business need driving this architecture decision?
- **Recommended architecture**: A specific, named approach - not a list of options without a recommendation.
- **Why this approach**: The two or three reasons this fits the requirements better than alternatives.
- **Tradeoffs**: What this approach gives up compared to alternatives.
- **Risks**: What could go wrong and how to mitigate it.
- **Minimal implementation path**: The simplest first step that delivers value and can be extended later.

## Things to Avoid

- Choosing streaming when hourly batch would meet the business requirement with a fraction of the complexity.
- Choosing distributed processing frameworks for data volumes that fit in a single BigQuery query.
- Ignoring team capability - an architecture that requires expertise the team does not have will fail in production.
- Designing without a backfill and replay strategy - all pipelines eventually need historical reprocessing.
- Skipping monitoring - an architecture with no alerting will fail silently until a stakeholder notices.
- Tool-first design - picking Kafka, Spark, or Flink before confirming the requirement justifies them.
