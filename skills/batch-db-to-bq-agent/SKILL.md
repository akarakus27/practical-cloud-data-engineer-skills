---
name: batch-db-to-bq-agent
description: Use this skill to plan and deliver an end-to-end BATCH migration of an operational database (on-prem or VM — MSSQL, Oracle, Postgres, MySQL) into BigQuery and onward to an internal NL-to-SQL agent (BigQuery Data Agent / Gemini Enterprise). It is the orchestrating playbook that sequences the phase skills (migration → validation → AI-ready → agent), enforces idempotency and reconciliation, and produces the architecture proposal. Use it when the source cannot do CDC (e.g. partition switching), latency is daily, and the consumer is a handful of business users asking questions in natural language.
---

# Batch DB → BigQuery → Agent (Playbook)

## Purpose

This is the **orchestrating playbook** for a recurring engagement shape: take an operational
database that is updated in **daily batch** (no usable CDC), land it in BigQuery cleanly and
**verifiably**, model it so a natural-language agent can answer correctly, and expose it to a
small group of internal business users. It does not replace the phase skills — it **sequences**
them and carries the hard-won decisions that the individual skills don't encode.

> This playbook coordinates, in order:
> `data-migration-to-gcp` (B) → **validation gate** → `ai-ready-data-modeling` (C) →
> `gemini-enterprise` / `vertex-ai-agent` / `bigquery-ai` (D).
> Also pulls in `dataform-engineering`, `airflow-composer`, `gcp-cost-optimization`,
> `bigquery-optimization`, and `data-quality-checks` at the right step.
> Before naming any GCP service, confirm its current status with `gcp-docs-research`.

## When this playbook applies (and when it does NOT)

Use it when **all** of these hold:
- Source is an operational DB (MSSQL/Oracle/Postgres/MySQL), on-prem or on a VM.
- The required latency is **daily** (or slower) — not minute-level.
- CDC is unavailable or unreliable. **The classic disqualifier is partition switching**: the
  source swaps whole partitions in/out, so Datastream/CDC sees no row-level events. Batch
  `SELECT` over a date column is then the only correct extraction.
- The consumer is an **NL→SQL agent for a few internal users**, not a high-QPS app.

Do **not** use it (use `data-migration-to-gcp` / `streaming-data-pipelines` directly) when the
requirement is true low-latency CDC, a one-off file dump, or a full data-warehouse-to-BQ
re-platform with lots of SQL to translate.

## Discovery: grill the requirements before proposing anything

Do **not** produce an architecture until the assumptions are settled. A wrong assumption baked
into the proposal costs far more than the questions cost. Run the discovery questions below as a
**grilling loop**, not a one-shot form:

1. Ask the questions. For each answer, ask *why* and *how do we know* until it stops moving.
2. Write every answer — and every still-open item — into an **Assumption Ledger** (see below).
3. If an answer is missing or guessed, mark it `ASSUMED` and state the risk if the guess is wrong.
4. Only when no `BLOCKING` item remains do you draft the architecture. Carry the ledger into the
   proposal so the client sees exactly what the design rests on.

> Stop and ask rather than assume whenever the answer changes the *shape* of the architecture
> (extraction method, network path, idempotency strategy, ACL). Assume freely only on reversible
> details that a later step can change cheaply.

### Discovery questions to settle first

1. **Why no CDC?** Confirm the real reason. Partition switching, no log access, vendor lock,
   or just cost? This decides extraction and is the most-cited justification in the proposal.
   *Grill:* if they "think" CDC is off, verify against the source — don't take it on faith.
2. **Network path** to the source — VPN / Interconnect / public IP + allowlist? This is the
   most commonly missing box in a first-draft architecture. Name it explicitly.
   *Grill:* get the actual subnet/route and the egress firewall owner, not "it's on the VPN."
3. **Volume & table shape** — total GB, table count, dim vs fact split, largest fact, the
   date/partition column on each fact. *Grill:* a table with **no usable date column** can't be
   incrementally loaded — find that out now, not at backfill time.
4. **History depth** — how many years to backfill, and is there a clean date column to chunk on?
5. **Orchestration need** — does this need cross-DAG dependencies, retries, and backfill
   (→ Composer), or is a Scheduler-triggered single job enough? Decide on need, not reflex.
6. **Users & ACL** — how many users, do they have *different* data-access rights? If yes, ACL
   must be modeled into the data (Phase C), not bolted on at the agent.
7. **Extraction correctness** — does the source query use `NOLOCK`/`READ UNCOMMITTED`? If so,
   dirty reads can pull uncommitted or torn rows; the reconciliation gate must catch the drift,
   or the read isolation must change. *Grill:* confirm whether dirty reads are acceptable for
   each table, or quietly corrupting the warehouse.
8. **Truncate-and-reload vs partition-replace** — if the current job does a full `isTruncate`
   reload of a fact every run, confirm whether that is intended or a stand-in for a missing
   incremental strategy. Full-reload of a large fact is the thing this playbook exists to fix.

### Assumption Ledger (carry it through to the proposal)

| # | Assumption | Status | Source / how verified | Risk if wrong |
|---|---|---|---|---|
| 1 | e.g. "no CDC: source uses partition switching" | CONFIRMED / ASSUMED / BLOCKING | DBA call 2026-06-26 | extraction method is wrong |

- **CONFIRMED** — verified against the source or a named owner.
- **ASSUMED** — reasonable default; safe only because a later step can change it cheaply.
- **BLOCKING** — the architecture cannot be correct until this is answered. No proposal while any
  BLOCKING row is open.

## Reference architecture (the shape that works)

```
Source DB (on-prem/VM, no CDC)
  └─[VPN/Interconnect + Secret Manager creds]→ Cloud Run Jobs (extract, batch SELECT)
       ├→ Option A: direct BigQuery landing/staging (fastest simple path)
       └→ Option B: GCS RAW (Parquet, immutable partitions) when replay/audit/file archive is needed
            └─[BQ batch load]→ BigQuery landing
                 └→ Dataform medallion: landing → staging → core(dim SCD2 + fact) → mart
                      ├─ VALIDATION GATE (reconciliation assertions)  ← fact won't promote if red
                      └→ AI-Ready Layer (Phase C: descriptions, grain, ACL/DLP, semantic dict, golden Q&A)
                           └→ BigQuery Data Agent (NL→SQL, A2A) → Gemini Enterprise (N internal users)
   orchestration: Cloud Composer (Airflow) — Backfill DAG (one-time) + Daily DAG
```

Why these choices (defend them in the proposal):
- **Cloud Run Jobs, not Dataflow** — no managed service covers a live on-prem DB → BQ/GCS batch
  pull/load (Storage Transfer = files only; DTS can't reach a live on-prem DB). A custom extractor is
  the *correct* exception to "avoid custom jobs," and it has zero idle cost. Dataflow is overkill
  for a straight copy.
- **Do not force GCS RAW.** Prefer direct BigQuery landing/staging when it is faster, simpler, and
  still idempotent and validated. Use GCS RAW when replay, audit archive, file-based transfer,
  or cheap bulk reload is a real requirement. Never transform on the first hop unless there is a
  recoverable raw state elsewhere.
- **Composer vs Scheduler** is a *cost-justified* decision: Composer's ~fixed monthly floor buys
  cross-DAG dependency, retry, and backfill. If the project genuinely needs those, justify it; if
  not, Scheduler is an order of magnitude cheaper. Put both numbers in the proposal.

## Load strategy: three patterns

| Pattern | Tables | Source query | BQ write |
|---|---|---|---|
| **Full load** | small/medium dims (product, store, category) | `SELECT * FROM t` | `WRITE_TRUNCATE` |
| **Rolling window** | late-arriving facts (returns, corrections, stock) | `WHERE date >= {{ ds }} − N days` | **partition-replace** the last N partitions |
| **Incremental** | large stable facts (POS, txn log) | `WHERE date = {{ ds }}` | **partition-replace** `t$YYYYMMDD` |

**Idempotency rule (do not get this wrong):** large incremental facts must use
**partition-replace** (truncate the `$YYYYMMDD` partition, then write), **never `WRITE_APPEND`**.
Append double-counts rows on the backfill→daily overlap day and on any retry. Partition-replace
makes every re-run produce the same state — the whole point of an idempotent load.

**Ordering rule:** facts never promote to `core` before their dimensions (especially SCD2) are
ready. Let the Dataform DAG enforce the dim-before-fact order; don't rely on run timing.

## Backfill as a separate one-time phase

- Separate DAG, manually triggered, not the daily DAG.
- Chunk history by month over the date column; run Cloud Run Jobs in parallel
  (e.g. `--tasks=24 --parallelism=6`), each task owning one month → its own BQ partition or GCS partition.
- Hand-off: backfill loads up to yesterday; the daily pipeline starts today. The one overlap day
  is safe **because** the load is partition-replace, not append.

## The Validation Gate (this is non-negotiable)

"Migrated" ≠ "migrated correctly." Before any table is declared done — and before facts promote
to `core` — run reconciliation, embedded as **Dataform assertions** so a red check blocks
promotion and the agent never serves wrong data:

1. **Row count** — source `COUNT(*)` vs BQ `COUNT(*)`, within an explained tolerance only.
2. **Value checksum** — `SUM()`/aggregate hash on money & quantity columns must match. Counts can
   tie while values drift; this is the sneakiest failure. Verify **values**, not just counts.
3. **Type & encoding fidelity** — `MONEY/DECIMAL → NUMERIC` with no decimal loss; dates/timestamps/
   timezones/NULLs preserved; **UTF-8 with no mojibake** (verify locale-specific characters, e.g.
   Turkish `ç ş ğ İ ı`, in product/store names).
4. **Idempotent re-run** — loading the same partition twice yields the same target state.

Hand off the deeper checks to `data-quality-checks`; keep these four as the gate.

## Phase C is mandatory (the #1 hallucination cause)

The `mart` layer is analytics-ready but **not** agent-ready. Between `mart` and the Data Agent,
run `ai-ready-data-modeling`:
- **Metadata** — every table/column gets a description + owner. The agent only knows
  `net_sales` vs `gross_sales` from the column description. No description = wrong SQL.
- **Grain** — "one row = what" is explicit and deduplicated on the canonical key, or the agent
  silently inflates totals.
- **Sensitivity & ACL** — PII labeled (DLP); per-user row/column access modeled **into the data**.
  If users have different rights, restricted data must not leak through the agent's answer.
- **Semantic dictionary & golden Q&A** — pin business metrics (revenue, stock-turn, return rate)
  to one definition; build a 15–20 question golden set to evaluate the agent.

Skill rule: **answer quality = data quality.** Fix it in the data, not the prompt.

## Cost-control measures (apply from day one)

- **Partition + clustering** on every fact — date partition + frequently-filtered cluster keys;
  cuts agent `SELECT *` scans 80–90%.
- **`maximum_bytes_billed`** per agent query (e.g. 1–5 GB) so one runaway NL question can't blow
  up the bill.
- **Materialized views** for the agent's frequent aggregations (daily sales, stock summary).
- **Long-term storage** discount kicks in automatically on untouched partitions.

**Cost model must include the agent licence.** The biggest recurring line item is usually
**Gemini Enterprise per-user licensing** (≈ $30/user/mo, annual), which dwarfs the infra
(often ~$20–55/mo serverless, or +Composer's fixed floor). A cost table that omits the licence
is misleading — always include it. Defer current pricing to `gcp-cost-optimization` /
`gcp-docs-research`; never quote rates from memory.

## Deliverable: the architecture proposal

These engagements are won/communicated with a slide proposal. Produce a self-contained
**HTML deck** (16:9), render it to PDF with headless Chrome
(`chrome --headless=new --no-pdf-header-footer --print-to-pdf=out.pdf file.html`,
with `@page { size: 1280px 720px; margin: 0 }` so each slide is one landscape page).
Use **official Google Cloud product SVG icons inlined** (so the PDF renders offline), not emoji.
A complete deck covers: title · key decisions · end-to-end diagram · load strategy · backfill ·
**validation/reconciliation** · cost (with licence) · **AI-ready layer (Phase C)** · optimization.

## Output Format

- **Assumption ledger** — the grilling table, with every BLOCKING item resolved before the rest.
- **Engagement summary** — source, volume, why-batch-not-CDC, users, latency.
- **Architecture** — the diagram above, tailored; every box named including network + secrets.
- **Load plan** — which tables fall into full / rolling / incremental, with the idempotency note.
- **Backfill plan** — chunking, parallelism, and the overlap-day hand-off.
- **Validation plan** — the four reconciliation checks as concrete Dataform assertions.
- **Phase C plan** — metadata, grain, ACL/DLP, semantic dictionary, golden Q&A.
- **Cost** — infra options + the agent licence line, deferring rates to the cost skill.
- **Proposal** — the HTML→PDF deck if the client expects one.

## Things to Avoid

- Drafting the architecture before the grilling loop closes every BLOCKING assumption.
- Treating the discovery questions as a one-shot form instead of grilling each answer to bedrock.
- `NOLOCK`/dirty reads on facts without a reconciliation check that would catch the resulting drift.
- A full truncate-and-reload of a large fact every run, where partition-replace was the real need.
- Reaching for Datastream/CDC when the source does partition switching — it sees nothing.
- `WRITE_APPEND` on incremental facts — use partition-replace, or you double-count.
- Transforming on the first hop with no immutable GCS RAW copy.
- Declaring success on row counts alone — checksum the values and the encoding.
- Skipping Phase C and trying to fix agent hallucination with prompts.
- A cost table that omits the agent (Gemini Enterprise) per-user licence.
- Hardcoding source credentials instead of Secret Manager.
- Leaving the network path (VPN/Interconnect/allowlist) unnamed in the diagram.
- Quoting GCP prices or service names from memory instead of confirming via the docs skill.
- Building the proposal PDF with emoji instead of official inlined GCP product SVGs.
