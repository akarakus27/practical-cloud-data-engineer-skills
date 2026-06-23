# BigQuery AI Prompt

Use this prompt to run AI inside BigQuery — generation, embeddings, semantic search, or SQL-native RAG over data already in BigQuery.

```text
Use the bigquery-ai skill. Use the gcp-docs-research skill to confirm current function signatures, GA/Preview status, and default model ids before relying on them.

I want to run AI inside BigQuery over data that already lives there.

Context:
- Goal: [classification / extraction / summarization / embeddings / semantic search / RAG]
- Source table(s): [project.dataset.table, row counts, largest tables]
- Scale: [thousands / millions / billions of rows]
- Team style: [SQL-centric / mixed]
- Downstream use: [serving table / dashboard / feeds Gemini Enterprise grounding]
- Cost ceiling: [if known]

Please return:
- Approach (which BQ AI capability and why, with a current doc reference)
- SQL written to run on a LIMIT sample first
- Cost estimate (rows × inference, bytes scanned) and how to cap it
- Validation of generated/embedded output before it lands in a trusted table
- Hand-off note if this feeds gemini-enterprise or vertex-ai-agent
```
