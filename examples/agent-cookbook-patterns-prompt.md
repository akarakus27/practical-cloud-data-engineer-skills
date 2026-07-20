# Agent Cookbook Patterns Prompt

Use this prompt to adapt cookbook-style AI agent examples into this GCP data engineering skill pack.

```text
Use the agent-cookbook-patterns skill. Use the gcp-docs-research skill to verify current official GCP docs before recommending product names, APIs, model IDs, pricing, quotas, or deployment steps.

I want to adapt this external AI cookbook idea into our GCP-focused data engineering skill pack.

Cookbook idea:
- Source/inspiration: [link or short description]
- Pattern type: [tool use / RAG / structured extraction / batch summarization / evaluation / observability / deployment]
- Intended users: [data team / analysts / business users / platform team]

GCP context:
- Target AI layer: [Gemini Enterprise / Vertex AI custom agent / BigQuery AI / unsure]
- Data location: [BigQuery / Cloud Storage / SaaS connector / not migrated yet]
- Data is AI-ready: [yes/no - chunking, metadata, source URIs, ACLs, freshness]
- Security constraints: [PII, restricted datasets, per-user ACLs, VPC-SC, CMEK]
- Production needs: [latency, expected volume, cost ceiling, monitoring, rollback]

Please return:
- Problem Summary
- Cookbook Pattern
- GCP-Native Adaptation
- Implementation Steps
- Validation
- Risks / Notes
```