---
name: bigquery-ai
description: Use this skill for AI inside BigQuery — generative and embedding SQL functions (AI.GENERATE, AI.GENERATE_TABLE, AI.EMBED, AI.SIMILARITY), semantic/vector search (VECTOR_SEARCH, vector indexes), BigQuery ML, and building RAG entirely in SQL over data already in BigQuery. Use when the team is SQL-centric, data is in BigQuery, or you need batch AI at warehouse scale.
---

# BigQuery AI

## Purpose

This skill helps run AI **inside BigQuery** — generation, embeddings, semantic search, and
SQL-native RAG — over data that already lives in BigQuery. It is the right choice for
SQL-centric teams, batch AI at warehouse scale, and when you want to avoid moving data out of
BQ to add AI. Often feeds the prepared/embedded data into `gemini-enterprise` grounding.

> **Confirm function names, GA/Preview status, and default models in docs.** BigQuery's gen-AI
> surface evolves fast (functions move from Preview to GA; default model endpoints change). Use
> `gcp-docs-research` against `docs.cloud.google.com/bigquery` before relying on a signature or
> a default model id.

## Capabilities (verify current status)

- **Generation:** `AI.GENERATE`, `AI.GENERATE_TABLE` — send rows to a Gemini model and return
  text or structured columns. Useful for classification, extraction, summarization at scale.
- **Embeddings:** `AI.EMBED` — generate embeddings in SQL; `AI.SIMILARITY` for direct comparison.
- **Semantic / vector search:** `VECTOR_SEARCH` over precomputed embeddings, backed by a
  **vector index** for scale (millions+ rows). One-step similarity for smaller sets.
- **BigQuery ML:** train/serve models in SQL where a classic ML model fits better than an LLM.
- **RAG in SQL:** parse documents → embed → `VECTOR_SEARCH` to retrieve → `AI.GENERATE` to
  answer with the retrieved context, all within BigQuery.

## Build Flow

1. **Confirm the data is AI-ready.** Grain, dedup, chunking, source URIs from
   `ai-ready-data-modeling`. Embeddings on dirty data retrieve dirty results.
2. **Choose the right tool.** LLM generation vs. classic BQML; one-step similarity vs. indexed
   `VECTOR_SEARCH`. Don't reach for an LLM where a cheap deterministic SQL transform works.
3. **Embed deliberately.** One consistent embedding model across the corpus; store embeddings
   in a column and build a vector index when scaling beyond small sets.
4. **Control cost.** AI functions call a model per row — estimate token/row cost before running
   on a full table. Test on a `LIMIT` sample first; filter rows before generating.
5. **Build RAG in SQL** when appropriate: retrieve top-k with `VECTOR_SEARCH`, pass results into
   `AI.GENERATE`, and keep the source URI for citation.
6. **Validate output.** Spot-check generated/extracted values; never load model output to a
   trusted table without a quality check.

## Cost & Correctness Checklist

- **Row count × per-row inference** estimated before a full-table run.
- **Sampled first** (`LIMIT`) and filtered to only the rows that need AI.
- **Embedding model consistent** across the whole corpus.
- **Vector index** present when scaling `VECTOR_SEARCH`; partition/cluster considered.
- **Determinism note** — generative output varies; downstream logic tolerates that.
- **Source URIs** preserved through retrieval for citation.
- **Output validated** before it lands in a trusted/serving table.

## Output Format

- **Approach** — which BQ AI capability and why (with a current doc reference).
- **SQL** — the query, written to run on a sample first.
- **Cost estimate** — rows × inference, bytes scanned, and how to cap it.
- **Validation** — how to confirm generated/embedded output is correct.
- **Hand-off** — if this feeds `gemini-enterprise`/`vertex-ai-agent`, what it provides.

## Things to Avoid

- Running an AI function over a full large table before sampling and estimating cost.
- Using an LLM where a deterministic SQL transform or BQML model is cheaper and correct.
- Mixing embedding models across one corpus (breaks similarity).
- Scaling `VECTOR_SEARCH` with no vector index.
- Trusting generated output without validation before it lands in a serving table.
- Relying on a function signature or default model id from memory instead of current docs.
- Embedding data that has not passed `ai-ready-data-modeling`.
