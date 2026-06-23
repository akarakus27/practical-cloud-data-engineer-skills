# Architecture Review Prompt

Use this prompt when you want Claude Code to review a cloud data platform architecture or help design a new pipeline.

```text
Use the cloud-data-platform-review skill (or etl-elt-architecture skill for a specific pipeline design question).

Please review this cloud data platform architecture.

Context:
- Company/team size: [team size, number of engineers]
- Business domain: [e-commerce, fintech, SaaS, logistics, etc.]
- Primary cloud: [GCP / AWS / Azure]
- Data volume: [current daily/monthly ingestion volume in rows or GB]
- Latency requirement: [real-time, near-real-time, hourly, daily]
- Primary consumers: [analysts, BI dashboards, ML models, product features, etc.]

Current architecture:
- Ingestion: [describe how data enters the platform]
- Storage: [describe raw and processed storage]
- Transformation: [describe transformation layer and tooling]
- Orchestration: [describe scheduling and dependency management]
- Serving: [describe how consumers access data]
- Monitoring: [describe current alerting and observability]
- Governance: [describe ownership, access control, and cataloging]

Known problems or questions:
[Describe what is not working well or what decision you need help with]

Please:
1. Summarize the current architecture and identify the main strengths.
2. Identify reliability, observability, governance, and cost risks.
3. Identify missing components that would reduce operational risk.
4. Recommend specific improvements in priority order.
5. Suggest a minimal first step if the team is starting from scratch or modernizing.
```
