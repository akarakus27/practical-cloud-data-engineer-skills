---
name: gemini-enterprise
description: Use this skill when building on Gemini Enterprise (the Google Cloud agent platform, formerly Vertex AI Agent Builder / Agentspace) — creating data stores, grounding answers in enterprise data, configuring connectors, enforcing access control, and shipping an enterprise search/agent experience over migrated GCP data. Use after data is migrated and AI-ready.
---

# Gemini Enterprise

## Purpose

This skill helps build an enterprise search + agent experience on **Gemini Enterprise**, where
business users ask natural-language questions and get answers **grounded** in the
organization's own data. It assumes the data is already migrated (Phase B) and AI-ready
(Phase C).

> **Naming is volatile — verify first.** In 2026, "Vertex AI Agent Builder / Agentspace"
> consolidated largely under **Gemini Enterprise (Agent Platform)**. Product names, connector
> availability, and GA/Preview status change frequently. **Always confirm current names and
> capabilities with the `gcp-docs-research` skill** before giving steps, starting from
> `docs.cloud.google.com/gemini-enterprise-agent-platform` and the Gemini Enterprise
> release notes.

## Core Concepts

- **Data store** — the indexed corpus the platform retrieves from. Can be backed by your data
  (e.g. Cloud Storage, BigQuery) or by **connectors** to SaaS systems.
- **Grounding** — tethering model output to verifiable sources so answers cite real data and
  hallucinate less. Sources can be: your data store, Google Search (web grounding), or
  Google Maps (geospatial).
- **Connectors** — managed integrations that index third-party systems into a data store
  (availability and Preview/GA status change — verify in docs).
- **Agent / app** — the user-facing experience layered over data stores and grounding, with
  optional actions.

## Setup Flow

1. **Confirm AI-readiness.** Data store quality is bounded by what `ai-ready-data-modeling`
   produced: clean chunks, source URIs, ACL metadata, freshness. If those are missing, go back.
2. **Choose the data store source.** Your data (GCS/BigQuery) vs. a managed connector.
   Match this to where Phase C placed the prepared data.
3. **Create and index the data store.** Confirm chunking/parsing settings match what the data
   needs (don't let default parsing re-chunk already-curated documents badly).
4. **Configure grounding.** Ground to your data store; add web/Maps grounding only if the use
   case genuinely needs external facts. Keep grounding scoped to reduce wrong-source answers.
5. **Enforce access control.** Map the ACL metadata from Phase C so each user only retrieves
   permitted content. Test that a low-privilege user cannot surface restricted data.
6. **Build the agent/app.** Define instructions, allowed sources, and any actions. Keep
   instructions specific; over-broad instructions degrade grounding precision.
7. **Evaluate.** Run the golden Q&A set; confirm answers cite the right sources.

## Grounding Quality Checklist

- **Right source scope** — grounded to the intended data store, not accidentally to the open web.
- **Citations resolve** — every answer's cited source URI points to real, current content.
- **No stale answers** — data store refresh cadence matches the source's change rate.
- **ACL enforcement** — restricted content never appears for unauthorized users (test explicitly).
- **Chunk quality** — retrieved snippets are self-contained and on-topic (traces back to Phase C).
- **Fallback behavior** — when nothing relevant is found, the agent says so instead of inventing.

## Output Format

- **What we're building** — data store + grounding + agent scope.
- **Configuration steps** — concrete, with current GCP doc references.
- **Access control plan** — how per-user permissions are enforced end to end.
- **Evaluation plan** — golden Q&A, citation checks, ACL leak test.
- **Cost & refresh notes** — indexing, query/inference cost, and refresh cadence.

## Things to Avoid

- Building the data store on data that has not passed `ai-ready-data-modeling`.
- Using product/connector names from memory without confirming current status in docs.
- Grounding to the open web when the answer must come only from internal data.
- Letting default parsing re-chunk curated documents and destroy context.
- Ignoring ACL enforcement and leaking restricted content in answers.
- Shipping without a golden Q&A evaluation and citation verification.
- Treating a stale data store as a configuration detail — it produces confidently wrong answers.
