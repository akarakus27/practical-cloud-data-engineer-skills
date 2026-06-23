# AI-Ready Data Modeling Prompt

Use this prompt after data is migrated to GCP and before building any Gemini/Vertex agent, to make the data produce accurate, non-hallucinated answers.

```text
Use the ai-ready-data-modeling skill.

My data is migrated to GCP. Assess whether it is ready for an AI agent and tell me what to fix.

Context:
- Data location: [BigQuery dataset / GCS bucket]
- Data type: [structured tables / documents / mixed]
- Intended AI use: [Gemini Enterprise grounding / Vertex agent RAG / BigQuery AI]
- Users & permissions: [single audience, or multiple users with different access]
- Refresh need: [how often the source changes]
- Known issues: [duplicates, missing descriptions, long documents, PII, etc.]

Please return:
- Readiness assessment per dimension (grain, metadata/governance, chunking, embeddings, freshness, ACLs)
- Required changes (concrete cleanup, modeling, chunking, labeling steps)
- Embedding decision (BigQuery vs managed store) and why
- Refresh plan
- A draft golden Q&A set for later evaluation
- Hand-off note for the chosen AI-layer skill
```
