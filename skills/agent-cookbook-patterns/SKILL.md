---
name: agent-cookbook-patterns
description: Use this skill when adapting cookbook-style AI agent examples into this GCP data engineering skill pack. Focus on reusable patterns for tool use, RAG, structured outputs, evaluations, observability, and production safety. Keep the implementation target on GCP: Gemini Enterprise Agent Platform, Vertex AI / Agent Runtime, BigQuery AI, Cloud Run, Cloud Logging, Cloud Monitoring, and Secret Manager.
---

# Agent Cookbook Patterns

## Purpose

This skill turns external AI cookbook ideas into **GCP-native, production-aware agent patterns**.
Use it when a user wants to add or adapt examples like Anthropic's Claude Cookbooks without
changing this pack's target platform.

The goal is not to copy vendor-specific notebooks. The goal is to extract the useful engineering
pattern, then rewrite it for the existing Migration -> AI flow:

1. Discovery & plan
2. Data migration to GCP
3. AI-ready data modeling
4. AI layer: `gemini-enterprise`, `vertex-ai-agent`, or `bigquery-ai`
5. Validate & monitor

## Current GCP Docs First

Before recommending an implementation path, use `gcp-docs-research` to confirm current official
docs for the relevant GCP surface.

Start here when applicable:

- Gemini Enterprise Agent Platform overview and scale docs:
  `https://docs.cloud.google.com/gemini-enterprise-agent-platform`
- Agent Runtime, tracing, logging, monitoring, sessions, evaluation, and Agent Gateway:
  `https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale`
- RAG Engine:
  `https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/rag-engine/rag-overview`
- BigQuery AI:
  `https://cloud.google.com/bigquery/docs/bigquery-ai`

If official docs have renamed a product or moved a feature, follow the docs and call out the change.

## Pattern Mapping

Map cookbook examples into this pack as follows:

| Cookbook idea | GCP-native target | Companion skill |
|---|---|---|
| Tool/function calling | Custom agent tools with typed schemas, idempotency, and guarded side effects | `vertex-ai-agent` |
| Enterprise RAG / citations | Gemini Enterprise data store, RAG Engine, or BigQuery `VECTOR_SEARCH` | `gemini-enterprise`, `vertex-ai-agent`, `bigquery-ai` |
| Structured extraction | BigQuery AI generation/extraction or agent tool output schema | `bigquery-ai`, `vertex-ai-agent` |
| Batch summarization/classification | BigQuery AI over sampled and cost-bounded row sets | `bigquery-ai` |
| Agent evaluation | Golden Q&A, tool-call accuracy, citation checks, ACL leak tests, cost/latency tests | `vertex-ai-agent`, `gemini-enterprise` |
| Observability | Cloud Logging, Cloud Monitoring, Cloud Trace, token/cost metrics, retrieval traces | `gcp-sre-reliability`, `data-observability` |
| Secure execution | Secret Manager, least-privilege service accounts, Agent Gateway, confirmation gates | `gcp-security-review` |

## Adaptation Flow

1. **Identify the real pattern.** Name the capability being adapted: tool use, RAG, extraction,
   evaluation, monitoring, or deployment.
2. **Keep the GCP boundary.** Treat Claude/OpenAI/other cookbook content as inspiration only.
   The target architecture remains GCP.
3. **Confirm phase readiness.** For RAG or grounded agents, verify migration and AI-ready data
   are complete. If not, route back to `data-migration-to-gcp` or `ai-ready-data-modeling`.
4. **Choose the minimum GCP surface.**
   - No-code enterprise search/agent: `gemini-enterprise`
   - Custom coded tools, RAG, deployment: `vertex-ai-agent`
   - SQL-native batch AI or warehouse RAG: `bigquery-ai`
5. **Define a runnable example.** Keep examples small: one dataset, one tool, one evaluation set,
   one monitoring path.
6. **Add production guardrails.** Include IAM, secrets, idempotency, retry behavior, cost controls,
   logging, metrics, and rollback notes.
7. **Validate.** Provide checks for answer quality, citations, ACL enforcement, tool-call accuracy,
   cost, latency, and failure handling.

## Example Design Template

Use this shape when adding a new cookbook-style example:

- **Use case** - what the agent or AI workflow does.
- **Phase readiness** - migration status, AI-ready status, data freshness.
- **GCP services** - Gemini Enterprise Agent Platform, BigQuery AI, Cloud Run, Secret Manager, etc.
- **Data contract** - source tables/documents, grain/chunking, source URI, ACL metadata.
- **Tool contract** - name, purpose, typed inputs, typed outputs, idempotency, side effects.
- **Prompt/instructions** - precise scope, refusal rules, citation requirement.
- **Evaluation** - golden Q&A, tool-call tests, citation checks, ACL leak tests.
- **Observability** - logs, traces, metrics, cost counters, alert owner, runbook.
- **Rollback** - versioned deployment or config rollback path.

## Production Checklist

- Official GCP docs checked and cited for current product names and APIs.
- Data has completed migration and AI-ready modeling when grounding is involved.
- Secrets are externalized to Secret Manager; no hardcoded keys, project IDs, or tokens.
- Service accounts are least-privilege and scoped to the agent's tools and retrieval sources.
- Side-effecting tools are idempotent or require explicit confirmation.
- Retrieval enforces ACLs and returns source URIs for citation.
- Cost is bounded by sampling, limits, quotas, or alerting before full-scale runs.
- Evaluation covers successful answers, no-evidence answers, refusal behavior, and restricted data.
- Logs and traces avoid PII/secrets but preserve enough detail to debug failures.

## Output Format

- **Problem Summary**
- **Cookbook Pattern**
- **GCP-Native Adaptation**
- **Implementation Steps**
- **Validation**
- **Risks / Notes**

## Things to Avoid

- Copying vendor-specific notebooks directly into this GCP skill pack.
- Recommending Claude, OpenAI, AWS, Azure, Snowflake, or other non-GCP targets as the final platform.
- Building an agent before migration and AI-ready data are validated.
- Shipping examples with no cost control, no citations, no ACL test, or no monitoring path.
- Using remembered GCP API shapes, model IDs, or product names without current official docs.