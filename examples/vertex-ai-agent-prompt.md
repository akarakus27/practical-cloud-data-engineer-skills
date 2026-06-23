# Vertex AI Agent Prompt

Use this prompt to build a custom, code-controlled agent on Vertex AI / Gemini Enterprise Agent Platform with tools, RAG, and deployment.

```text
Use the vertex-ai-agent skill. Use the gcp-docs-research skill to confirm the current SDK, model ids, and deployment path before writing code.

I need a custom agent with developer control (tools, RAG, deployment) — a no-code app is not enough.

Context:
- Agent purpose: [what it does, what it must refuse]
- Tools/actions needed: [functions/APIs the agent must call; any side effects]
- Retrieval source: [BigQuery VECTOR_SEARCH / managed RAG Engine / other — where embeddings live]
- Data is AI-ready: [yes/no — ai-ready-data-modeling done?]
- Users & permissions: [single audience or per-user ACLs]
- Deployment target: [managed runtime / region / versioning needs]

Please return:
- Agent design (instructions, tools, retrieval source)
- Implementation steps with current GCP/SDK doc references
- Deployment plan (runtime, versioning, secrets, rollback)
- Evaluation plan (answer quality, tool-call accuracy, cost, latency, ACL leak test)
- Risks / safety guards
```
