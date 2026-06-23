---
name: ai-ready-data-modeling
description: Use this skill after data has been migrated to GCP and before building any Gemini/Vertex AI agent. It prepares data so AI grounding and RAG produce accurate, non-hallucinated answers — covering data cleanup, grain, metadata/governance, document chunking, access-control metadata, embedding strategy (BigQuery vs Vertex), and freshness. The bridge between data-migration-to-gcp and the AI layer.
---

# AI-Ready Data Modeling

## Purpose

Migrated data is **not** automatically ready for AI. This skill turns landed GCP data into a
clean, well-described, access-controlled, and (where needed) embedded form so that
Gemini Enterprise grounding, Vertex AI agents, and BigQuery AI produce accurate answers.

> This is **Phase C** in the flow (see `docs/MASTER-PROMPT.md`): it sits between
> `data-migration-to-gcp` (Phase B) and the AI layer (`gemini-enterprise`,
> `vertex-ai-agent`, `bigquery-ai`). Skipping it is the #1 cause of hallucinated and
> irrelevant agent answers.

## The Golden Rule

> **Answer quality = data quality.** An agent grounded on duplicated, stale, unlabeled, or
> badly chunked data will hallucinate and leak. Fix the data here, not with prompt tricks later.

## Readiness Dimensions

### 1. Correctness & grain
- Deduplicate on canonical keys; define clearly "one row / one document = what".
- Resolve conflicting records (which source wins?) before they reach the model.
- Remove test/garbage rows that would otherwise be retrieved and quoted as fact.

### 2. Metadata & governance
- Every table/column has a description, owner, and sensitivity label.
- Catalog the data (Dataplex) so the AI layer can discover and govern it.
- Record source lineage — where each fact came from, for traceable grounding.

### 3. Document data for grounding (RAG)
- **Chunking:** split long documents on semantic boundaries (headings, sections), not blind
  fixed-size cuts that sever context. Keep a chunk self-contained enough to answer from alone.
- **Context preservation:** carry the title/section/parent context into each chunk so a
  retrieved fragment is still interpretable.
- **Source URI / permalink:** every chunk keeps a pointer back to its origin for citation.
- **Access-control metadata:** attach ACL/permission metadata so the agent only retrieves what
  the asking user is allowed to see (critical — see security note below).
- **Clean text:** strip boilerplate, navigation, repeated headers/footers that pollute retrieval.

### 4. Embedding strategy
- Decide **where** embeddings live:
  - **In BigQuery** (`AI.EMBED`, `VECTOR_SEARCH`, vector index) — when data is in BQ and the
    team is SQL-centric or scale is large; hand off to `bigquery-ai`.
  - **In the managed data store** (Gemini Enterprise / Vertex) — when using connectors and the
    platform handles indexing; hand off to `gemini-enterprise` / `vertex-ai-agent`.
- Pick an embedding model deliberately and keep it consistent across the corpus (mismatched
  embedding models = broken similarity).

### 5. Freshness
- Define how often grounding data is refreshed. Stale data = confidently wrong answers.
- For changing sources, connect refresh to the CDC/transfer cadence set in migration.

## Readiness Checklist

- **Grain** is defined and deduplicated; no duplicate canonical keys.
- **Descriptions & owners** exist on every table feeding the AI layer.
- **Sensitivity labels** applied; PII identified (DLP) and masked/restricted as required.
- **Chunks** are semantically bounded, context-preserving, and carry a source URI.
- **ACL metadata** present so retrieval respects per-user permissions.
- **Embedding model** chosen and consistent; embedding location decided.
- **Freshness** SLA defined and wired to a refresh job.
- **Golden Q&A set** drafted to evaluate the AI layer later (Phase E).

## Security Note (must verify)

If the agent will serve multiple users with different permissions, **access control must be
modeled into the data now**. Retrieval that ignores ACLs will surface restricted content in
answers. Carry permission metadata on every chunk/row and confirm the AI layer enforces it.

## Output Format

- **Readiness assessment** — which dimensions pass, which fail, for this dataset.
- **Required changes** — concrete cleanup, modeling, chunking, or labeling steps.
- **Embedding decision** — BigQuery vs managed store, with the reason.
- **Refresh plan** — how grounding data stays current.
- **Hand-off** — which AI-layer skill to use next and what it can now assume.

## Things to Avoid

- Treating migration completion as AI-readiness.
- Blind fixed-size chunking that cuts sentences/tables mid-context.
- Dropping source URIs — answers then cannot be cited or verified.
- Mixing embedding models across the same corpus.
- Ignoring per-user ACLs and leaking restricted data through retrieval.
- Letting grounding data go stale with no refresh cadence.
- Fixing data problems with prompt engineering instead of fixing the data.
