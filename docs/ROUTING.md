# Skill Routing Guide

Use this guide to keep the skill pack fast and precise. The main performance rule is simple:
load the smallest set of instructions that can safely answer the task.

## Default Loading Strategy

1. Keep `AGENTS.md` as the always-on baseline for GCP scope, production safety, and response style.
2. Add one focused `SKILL.md` when the task clearly matches a domain.
3. Add `gcp-docs-research` only when the answer depends on current GCP product names, status, IAM roles, quotas, pricing, APIs, SQL functions, or release notes.
4. Use `practical-cloud-data-engineer` for broad or ambiguous work, not as a default companion for every focused skill.
5. Avoid loading more than two focused skills unless the request truly crosses boundaries.

## Quick Router

| User task | Load first | Pair with only if needed |
|---|---|---|
| BigQuery query cost or performance | `bigquery-optimization` | `sql-review` for correctness risk |
| SQL correctness, duplicates, joins, grain | `sql-review` | `bigquery-optimization` for BigQuery-specific cost |
| Dataform SQLX model | `dataform-engineering` | `bigquery-optimization` for expensive SQL |
| dbt model, macro, test, or build failure | `dbt-analytics-engineering` | `sql-review` for model logic |
| Python ETL / API ingestion script | `python-etl-pipeline` | `secure-data-engineering-review` for prod/security review |
| Airflow / Composer DAG | `airflow-composer` | `python-etl-pipeline` when task code is substantial |
| Streaming, Pub/Sub, Kafka, Dataflow streaming | `streaming-data-pipelines` | `systematic-pipeline-debugging` for incidents |
| Failed pipeline or wrong output | `systematic-pipeline-debugging` | Domain skill for the failing system |
| Data quality checks and assertions | `data-quality-checks` | `data-observability` for alerting/SLA design |
| Freshness, volume anomaly, schema drift monitoring | `data-observability` | `gcp-sre-reliability` for service health |
| Cost review | `gcp-cost-optimization` | Domain skill for the main cost driver |
| Platform architecture review | `cloud-data-platform-review` | `etl-elt-architecture` for pipeline shape |
| ETL vs ELT, batch vs streaming, CDC decision | `etl-elt-architecture` | `streaming-data-pipelines` if realtime remains likely |
| Lakehouse / BigLake / Iceberg decision | `data-lakehouse-review` | `gcp-docs-research` for current GCP support |
| Sensitive data, PII, masking, retention | `data-security-privacy` | `gcp-security-review` for GCP controls |
| GCP IAM, secrets, VPC-SC, CMEK, audit logs | `gcp-security-review` | `secure-data-engineering-review` for pipeline code |
| Secure production release review | `secure-data-engineering-review` | Runtime-specific skill |
| Terraform/OpenTofu for GCP | `gcp-infrastructure-iac` | `gcp-docs-research` for provider/resource details |
| CI/CD deployment for GCP data platform | `gcp-cicd-deployment` | `gcp-security-review` for deploy identity |
| SLOs, runbooks, incident response, quotas | `gcp-sre-reliability` | `data-observability` for data health |
| Database/file migration into GCP | `data-migration-to-gcp` | `gcp-docs-research` for tool status |
| Migrated data readiness for AI grounding | `ai-ready-data-modeling` | `data-governance-review` for ownership/metadata |
| Gemini Enterprise app | `gemini-enterprise` | `ai-ready-data-modeling`, `gcp-docs-research` |
| Custom Vertex AI / Gemini agent | `vertex-ai-agent` | `ai-ready-data-modeling`, `gcp-docs-research` |
| AI inside BigQuery SQL | `bigquery-ai` | `gcp-docs-research` for function signatures |
| Batch DB to BigQuery to natural-language agent | `batch-db-to-bq-agent` | Phase skills only when going deeper |
| Adapting AI cookbook patterns to GCP | `agent-cookbook-patterns` | `gcp-docs-research` |

## Prompt Pattern

Use this shape for best results:

```text
Use the repository AGENTS.md as baseline.
Use the <focused-skill> skill.

Task: <review / design / fix / optimize>
Context: <system, data volume, table grain, schedule, SLA, known issue>
Constraints: <GCP project limits, cost target, security constraints>
Output: <review format or exact deliverable>

<code, SQL, config, architecture, or logs>
```

## Anti-Patterns

- Loading every skill into a chat project or Custom GPT.
- Pairing `practical-cloud-data-engineer` with a focused skill for routine tasks.
- Asking for an agent build before migration and AI-ready data are validated.
- Asking for GCP product recommendations without allowing current official doc verification.
- Providing SQL without table grain, expected output grain, date filters, and known duplicate/null behavior.
