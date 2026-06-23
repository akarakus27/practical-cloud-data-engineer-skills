---
name: vertex-ai-agent
description: Use this skill when building a custom AI agent on Vertex AI / Gemini Enterprise Agent Platform with developer control — tool/function calling, retrieval-augmented generation (RAG Engine), grounding in GCP data, agent deployment (Agent Engine), evaluation, and production observability. Use when you need code-level control over the agent rather than a no-code enterprise app.
---

# Vertex AI Agent

## Purpose

This skill helps developers build, ground, deploy, and operate a **custom agent** on Google
Cloud — with explicit control over tools, retrieval, and deployment. Use it when
`gemini-enterprise` (no-code enterprise app) is too constrained and you need code-level control.
Assumes data is migrated (Phase B) and AI-ready (Phase C).

> **Verify the platform surface first.** Agent tooling on GCP (Agent Builder, Agent Engine,
> RAG Engine, ADK) has been consolidating under the **Gemini Enterprise Agent Platform**. Names,
> SDKs, and GA/Preview status change. Use `gcp-docs-research` to confirm the current API, model
> ids, and deployment path before writing code or commands.

## Agent Building Blocks

- **Model** — a current Gemini model; confirm the exact model id and region availability in docs.
- **Tools / function calling** — let the agent call your functions/APIs. Each tool needs a clear
  name, description, and typed parameters so the model calls it correctly.
- **Retrieval (RAG)** — ground answers in your corpus via a managed RAG Engine or your own
  vector store (e.g. BigQuery `VECTOR_SEARCH`; hand off to `bigquery-ai`).
- **Grounding** — tether outputs to retrieved sources and return citations.
- **Deployment** — host the agent as a managed runtime (Agent Engine) with versioning.
- **Evaluation & observability** — measure answer quality, tool-call accuracy, latency, cost.

## Build Flow

1. **Confirm AI-readiness and retrieval source.** Where do embeddings live (BigQuery vs managed
   store)? This was decided in `ai-ready-data-modeling` — don't re-decide arbitrarily.
2. **Define the agent contract.** System instructions, the question types it must handle, and
   what it must refuse. Keep instructions specific and testable.
3. **Define tools precisely.** Clear descriptions and typed params. Make tool calls idempotent
   where they cause side effects; never let the agent perform irreversible actions unguarded.
4. **Wire retrieval/grounding.** Connect the RAG source; return citations with every grounded
   answer. Confirm ACLs from Phase C are enforced at retrieval time.
5. **Deploy.** Use a managed runtime with versioning and a rollback path. Externalize config and
   secrets (Secret Manager) — never hardcode keys or project ids.
6. **Evaluate before shipping.** Golden Q&A for answer quality; a tool-call test set for correct
   function selection; check refusal behavior on out-of-scope questions.

## Tool Calling Checklist

- Each tool has an unambiguous description and typed parameters.
- Side-effecting tools are idempotent or guarded by confirmation.
- The agent cannot take irreversible/destructive actions without an explicit guard.
- Tool errors are handled — the agent degrades gracefully, not silently.
- Tool-call accuracy is measured against a test set, not assumed.

## Production Readiness Checklist

- **Grounding citations** returned and verifiable.
- **ACL enforcement** at retrieval (no cross-user leakage).
- **Cost controls** — token usage and retrieval cost estimated, with alerting.
- **Latency** within target; retrieval and model calls profiled.
- **Versioning & rollback** for the deployed agent.
- **Observability** — log prompts, tool calls, retrieved sources, and failures (without logging secrets/PII).
- **Refusal behavior** — out-of-scope and no-evidence cases handled honestly.

## Output Format

- **Agent design** — purpose, instructions, tools, retrieval source.
- **Implementation steps** — concrete, with current GCP/SDK doc references.
- **Deployment plan** — runtime, versioning, secrets, rollback.
- **Evaluation plan** — answer quality, tool-call accuracy, cost, latency, ACL leak test.
- **Risks / notes** — cost, safety guards, failure handling.

## Things to Avoid

- Writing agent code against remembered SDK/API shapes without confirming current docs.
- Vague tool descriptions that cause wrong or missing tool calls.
- Letting the agent take destructive actions without a guard.
- Skipping retrieval ACL enforcement and leaking restricted data.
- Hardcoding model ids, project ids, or secrets instead of config + Secret Manager.
- Deploying with no evaluation, versioning, or rollback.
- Choosing a custom-coded agent when a `gemini-enterprise` no-code app would meet the need.
