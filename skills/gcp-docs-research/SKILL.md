---
name: gcp-docs-research
description: Use this skill before giving any GCP product guidance that depends on current names, status (GA/Preview), quotas, pricing, IAM roles, API signatures, or SQL function shapes. It defines the protocol for researching the official Google Cloud documentation on the web instead of answering from memory. Invoke it whenever a recommendation touches a fast-changing GCP surface — especially migration tooling and AI/agent products.
---

# GCP Docs Research

## Purpose

GCP product names, feature availability, and APIs change fast — especially around migration and
AI/agent products. This skill makes the agent **research the current official documentation
before advising**, instead of trusting potentially stale memory. It backs the
"always verify" rules in the migration and AI skills.

## When This Is Mandatory

Research before answering whenever the recommendation depends on:

- A GCP product's **current name or branding** (e.g. the Vertex AI Agent Builder → Gemini
  Enterprise consolidation).
- **GA vs. Preview** status, **quotas**, **regional availability**, or **pricing**.
- A **migration tool** choice (Datastream, Database Migration Service, BigQuery Migration
  Service, BigQuery Data Transfer Service, Storage Transfer Service, Dataflow).
- An **AI/agent** capability (Gemini Enterprise data stores/grounding/connectors, Vertex AI
  agents, RAG Engine, model ids).
- An **API signature, IAM role, gcloud command, or SQL function** (e.g. `AI.GENERATE`,
  `VECTOR_SEARCH`) you would otherwise write from memory.

## Research Protocol

1. **Prefer official domains.** Scope searches to `docs.cloud.google.com` and
   `cloud.google.com`. Treat blogs and third-party tutorials as secondary, not authoritative.
2. **Check release notes.** For any fast-moving product, open its **release notes** page to
   confirm the feature still exists, its current name, and its status.
3. **Read the specific reference page**, not just search snippets, for any API/function/role you
   will put in code or commands.
4. **Cite sources.** Every nontrivial technical claim gets a source URL inline or in a Sources list.
5. **Trust docs over memory.** If the documentation contradicts your prior assumption, follow the
   docs and explicitly tell the user what changed.
6. **State staleness honestly.** If docs are ambiguous or you cannot confirm, say so rather than
   guessing — flag it as "verify in console" instead of asserting.

## Useful Entry Points (confirm these still resolve)

- Migration: `cloud.google.com/solutions/data-migration`,
  `docs.cloud.google.com/bigquery/docs/migration-intro`,
  `docs.cloud.google.com/datastream`, `cloud.google.com/database-migration`
- Gemini Enterprise: `docs.cloud.google.com/gemini-enterprise-agent-platform`,
  Gemini Enterprise release notes
- BigQuery AI: `docs.cloud.google.com/bigquery/docs/generative-ai-overview`,
  `docs.cloud.google.com/bigquery/docs/vector-search-intro`
- Always re-check the relevant **release notes** page for current status.

## Output Format

- **Claim** — the specific guidance being made.
- **Source** — the official doc URL(s) that support it.
- **Status** — GA / Preview / changed name / deprecated, as stated in docs.
- **Caveat** — anything the docs leave ambiguous or that needs console verification.

## Things to Avoid

- Asserting a product name, status, price, or quota from memory when it can be checked.
- Citing a blog post as authoritative over the official docs.
- Skipping the release-notes check for fast-moving AI/agent and migration products.
- Writing API calls, IAM roles, or SQL functions from memory without confirming the reference.
- Hiding uncertainty — if it cannot be confirmed, say so.
