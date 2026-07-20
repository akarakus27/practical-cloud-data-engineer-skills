# practical-cloud-data-engineer-skills

> Practical Claude Code skills for cloud data engineers: SQL, BigQuery, Dataform, Airflow, Python ETL/ELT, GCP, cost optimization, data quality, governance, and security.

A Claude Code skill pack for Data Engineers and Cloud Data Engineers. This repository helps Claude Code review, design, optimize, and document real-world data engineering work with a practical mid-to-senior engineer mindset.

## What This Repository Is For

Use this skill pack when you want Claude Code to:

- Review SQL queries for correctness, grain, join logic, and performance.
- Optimize BigQuery workloads for cost, partition pruning, and clustering.
- Review Dataform SQLX models for dependency safety, incremental behavior, and assertions.
- Review dbt models, tests, incremental logic, and project conventions.
- Review Python ETL/ELT pipelines for idempotency, logging, error handling, and schema validation.
- Design and review streaming pipelines on Pub/Sub and Dataflow.
- Review Airflow / Cloud Composer DAGs for production readiness and operational safety.
- Design data quality checks and validation strategies.
- Design data observability - freshness, volume, schema change detection, and SLA alerting.
- Evaluate data lakehouse patterns, open table formats, and BigLake design.
- Identify GCP data platform cost optimization opportunities.
- Make practical ETL vs ELT and batch vs streaming architecture decisions.
- Review end-to-end cloud data platform designs.
- Review GCP data platform security: IAM, secrets, audit logging, encryption, and CI/CD pipeline hygiene.
- Review data governance: ownership, cataloging, lineage, retention, access reviews, contracts, and stewardship.
- Review data security and privacy: PII handling, masking, minimization, secure sharing, retention, and deletion.
- Review secure data engineering practices: pipeline secrets, IAM, CI/CD, logging, dependency hygiene, and release safety.
- Migrate data to GCP from on-prem databases, other clouds, and data lakes, with validation and rollback.
- Prepare migrated data so Gemini agents answer accurately (grain, chunking, metadata, embeddings, ACLs).
- Build AI on GCP: Gemini Enterprise data stores and grounding, custom Vertex AI agents, and AI inside BigQuery.
- Adapt cookbook-style AI agent examples into GCP-native patterns for tool use, RAG, structured outputs, evaluation, observability, and safe deployment.
- Research the current official GCP documentation before advising, instead of answering from stale memory.
- Provision and review GCP infrastructure as code (Terraform/OpenTofu): state, modules, environments, and drift.
- Design and review CI/CD for data platforms: pipelines, environment promotion, keyless auth, and rollback.
- Run reliable GCP services: SLIs/SLOs, alerting, incident response, capacity/quota, and on-call.

The goal is simple: make Claude Code behave like a practical cloud data engineer, not a generic assistant.

> Beyond data engineering, this pack also covers the **platform / system engineer and DevOps/SRE** work around a GCP data platform — infrastructure as code, deployment pipelines, and service reliability (`gcp-infrastructure-iac`, `gcp-cicd-deployment`, `gcp-sre-reliability`).

## End-to-End Flow: Migration → AI

This pack supports a full, ordered path from raw source data to a working Gemini agent on GCP:

```
Discovery → Data Migration → AI-Ready Data → AI Layer (Gemini Enterprise / Vertex Agent / BigQuery AI) → Validate & Monitor
```

The phases are sequential on purpose — an AI agent built on un-migrated or un-prepared data hallucinates and leaks. See [docs/MASTER-PROMPT.md](docs/MASTER-PROMPT.md) for the full behavior contract, and the `gcp-docs-research` skill for the "always verify current GCP docs" rule.

## Turn This Pack Into a Chatbot / Agent

You can run this skill pack as a conversational assistant in two ways — same "brain", different home:

- **A — Chat assistant (no code, ~1 hour):** Load the instructions and `SKILL.md` files into a Claude Project, ChatGPT Custom GPT, or Gemini Gem. Step by step: [docs/CHATBOT-SETUP.md](docs/CHATBOT-SETUP.md).
- **B — Gemini Enterprise agent (no-code, on GCP):** Index the files into a Gemini Enterprise data store, ground an app/agent on them, and share it with your team with IAM/ACLs. Step by step: [docs/GEMINI-ENTERPRISE-SETUP.md](docs/GEMINI-ENTERPRISE-SETUP.md).

Practical tip: mature the content in A first (fast feedback), then stand up B with the same files.

## Performance-Oriented Usage

For the best results, keep the always-on context small and load focused skills only when needed.
Use `AGENTS.md` as the baseline, then choose one focused `SKILL.md` for the current task. Do not
load the full skill pack into every chat or coding session; it increases context cost and can make
answers less precise.

See [docs/ROUTING.md](docs/ROUTING.md) for the recommended skill selection matrix.

## Who Should Use It

- Data engineers and analytics engineers working with BigQuery, Dataform, Airflow, and GCP.
- Teams that want consistent, practical, production-safe guidance from Claude Code.
- Engineers who want actionable recommendations instead of broad, generic advice.
- Anyone who wants Claude Code to understand data engineering tradeoffs by default.

## Included Skills

| Skill | Purpose |
|---|---|
| `practical-cloud-data-engineer` | General-purpose umbrella skill for all cloud data engineering work |
| `bigquery-optimization` | Optimize BigQuery queries for cost, partition pruning, and clustering |
| `dataform-engineering` | Review and create Dataform SQLX models safely |
| `dbt-analytics-engineering` | Review dbt models, tests, incremental logic, and project conventions |
| `sql-review` | Review SQL for correctness, joins, aggregation grain, and performance |
| `airflow-composer` | Review Airflow and Cloud Composer DAGs for production readiness |
| `python-etl-pipeline` | Review and refactor Python ETL/ELT pipelines |
| `streaming-data-pipelines` | Design and review Pub/Sub and Dataflow streaming pipelines |
| `data-quality-checks` | Design practical data quality checks and assertions |
| `data-observability` | Design freshness, volume, and schema change monitoring for data pipelines |
| `data-lakehouse-review` | Evaluate lakehouse architecture, open table formats, and BigLake design |
| `gcp-cost-optimization` | Identify cost optimization opportunities in GCP data platforms |
| `etl-elt-architecture` | Make practical ETL, ELT, batch, and streaming architecture decisions |
| `cloud-data-platform-review` | Review end-to-end cloud data platform designs |
| `gcp-security-review` | Review IAM, secrets, audit logging, encryption, and CI/CD security for GCP data platforms |
| `data-governance-review` | Review ownership, cataloging, lineage, retention, access governance, and data contracts |
| `data-security-privacy` | Review PII, sensitive data controls, masking, minimization, secure sharing, and deletion |
| `secure-data-engineering-review` | Review pipeline code security, secrets, IAM, CI/CD, logs, dependencies, and release safety |
| `data-migration-to-gcp` | Migrate data to GCP (Datastream, DMS, BigQuery Migration Service, Storage Transfer) with validation and rollback |
| `ai-ready-data-modeling` | Prepare migrated data for AI: grain, chunking, metadata, embeddings, freshness, and ACLs |
| `gemini-enterprise` | Build a grounded enterprise search/agent app on Gemini Enterprise (data stores, grounding, connectors) |
| `vertex-ai-agent` | Build a custom coded agent on Vertex AI: tool calling, RAG, deployment, and evaluation |
| `bigquery-ai` | Run AI inside BigQuery: AI.GENERATE, AI.EMBED, VECTOR_SEARCH, BigQuery ML, and SQL-native RAG |
| `agent-cookbook-patterns` | Adapt external AI cookbook examples into GCP-native agent, RAG, eval, observability, and deployment patterns |
| `gcp-docs-research` | Research the current official GCP docs before advising on fast-changing products |
| `gcp-infrastructure-iac` | Provision and review GCP infrastructure as code (Terraform/OpenTofu): state, modules, environments, drift |
| `gcp-cicd-deployment` | Design and review CI/CD for GCP data platforms: pipelines, promotion, keyless auth, rollback |
| `gcp-sre-reliability` | Run reliable GCP services: SLIs/SLOs, alerting, incident response, capacity, and on-call |

## Installation

### Option 1: Clone into your Claude Code skills directory

```bash
git clone https://github.com/akarakus27/practical-cloud-data-engineer-skills.git ~/.claude/skills/practical-cloud-data-engineer-skills
```

### Option 2: Copy a specific skill

Copy any skill directory into your Claude Code skills directory:

```bash
cp -r skills/bigquery-optimization ~/.claude/skills/
cp -r skills/practical-cloud-data-engineer ~/.claude/skills/
```

### Option 3: Reference from AGENTS.md

Add to your project's `AGENTS.md`:

```markdown
Use the practical-cloud-data-engineer skill for all data engineering work in this repository.
```

### Option 4: Use AGENTS.md for always-on guidance

Copy `AGENTS.md` into the root of your data engineering project for always-on instructions that apply without needing to invoke a skill explicitly:

```bash
cp AGENTS.md /path/to/your/project/AGENTS.md
```

### Option 5: Cursor — `.cursorrules`

Cursor does not have a skill system. Copy the `AGENTS.md` content into a `.cursorrules` file at your project root. Cursor reads this file automatically for every file in the project.

```bash
cp AGENTS.md /path/to/your/project/.cursorrules
```

To use a single focused skill instead of the full set, copy any `SKILL.md` file:

```bash
cp skills/bigquery-optimization/SKILL.md /path/to/your/project/.cursorrules
```

You can also add skills to Cursor's global rules directory so they apply across all projects:

```bash
cp skills/bigquery-optimization/SKILL.md ~/.cursor/rules/bigquery-optimization.mdc
cp skills/airflow-composer/SKILL.md ~/.cursor/rules/airflow-composer.mdc
```

Then enable the rule in Cursor Settings → Rules.

### Option 6: Codex (OpenAI)

Codex reads `AGENTS.md` natively. Copy it into the root of your project and Codex will apply the instructions automatically without any explicit invocation.

```bash
cp AGENTS.md /path/to/your/project/AGENTS.md
```

To use a single skill, copy its `SKILL.md` content into `AGENTS.md`:

```bash
cp skills/python-etl-pipeline/SKILL.md /path/to/your/project/AGENTS.md
```

For recurring work, prefer keeping `AGENTS.md` as the baseline and explicitly asking for the
focused skill in the prompt. Example: "Use the `python-etl-pipeline` skill for this review."

### Option 7: Chat assistants (Claude.ai / ChatGPT / Gemini)

For plain chat (no file system, no skill system), set the guidance up once as persistent context:

- **Claude.ai** — create a Project, paste the instructions into Custom Instructions, upload relevant `SKILL.md` files as Project Knowledge.
- **ChatGPT** — create a Custom GPT, paste into Instructions, upload `SKILL.md` files under Knowledge.
- **Gemini** — create a Gem, paste into Instructions, add `SKILL.md` files under Knowledge.

Use the chat-adapted instructions in [examples/chat-instructions.md](examples/chat-instructions.md) (they remove the file-writing behavior that does not apply in chat). Full step-by-step: [examples/chat-setup-prompt.md](examples/chat-setup-prompt.md).

## Usage Examples

**Review a BigQuery query for cost and correctness:**

```text
Use the bigquery-optimization skill.

Review this BigQuery query. Focus on partition pruning, bytes scanned, join cardinality, and any correctness risks.
```

**Review a Dataform model:**

```text
Use the dataform-engineering skill.

Review this Dataform incremental SQLX model. Check the unique key, incremental filter, late-arriving data handling, and assertions.
```

**Review a Python pipeline:**

```text
Use the python-etl-pipeline skill.

Review this Python ETL pipeline. The known issue is that rerunning it for the same date creates duplicate rows. Find the root cause and suggest the smallest safe fix.
```

**Review an Airflow DAG:**

```text
Use the airflow-composer skill.

Review this Airflow DAG for production readiness. Focus on idempotency, retries, timeouts, backfill safety, and failure alerting.
```

**Design data quality checks:**

```text
Use the data-quality-checks skill.

Design practical data quality checks for this BigQuery table. The grain is one row per order per day. The table feeds a revenue dashboard and a downstream Dataform model.
```

**Find GCP cost savings:**

```text
Use the gcp-cost-optimization skill.

Review our BigQuery usage and GCS storage setup for cost optimization opportunities. We are spending most on scheduled query runs and growing staging tables.
```

**Review a dbt model:**

```text
Use the dbt-analytics-engineering skill.

Review this dbt incremental model. Check the unique_key, watermark filter, late data handling, test coverage, and whether the materialization is appropriate.
```

**Review a streaming pipeline:**

```text
Use the streaming-data-pipelines skill.

Review this Pub/Sub consumer. We are seeing duplicate rows in BigQuery after retries. Identify the root cause and suggest the smallest safe fix.
```

**Architecture decision:**

```text
Use the etl-elt-architecture skill.

We need to decide between a streaming Pub/Sub pipeline and an hourly batch job for this use case. Latency requirement is 15-minute freshness. Help me evaluate the tradeoffs.
```

**Security review of a pipeline:**

```text
Use the gcp-security-review skill.

Review this Python ETL pipeline for security issues. Focus on credential handling, service account permissions, hardcoded secrets, and whether Secret Manager is used correctly.
```

**Governance review of a production dataset:**

```text
Use the data-governance-review skill.

Review this curated BigQuery dataset before we expose it to analysts. Focus on ownership, catalog metadata, lineage, retention, access review, and data contract gaps.
```

**PII and privacy review:**

```text
Use the data-security-privacy skill.

Review this pipeline for PII exposure. Focus on minimization, masking, secure joins, warehouse access controls, logs, exports, retention, and deletion behavior.
```

**Secure implementation review:**

```text
Use the secure-data-engineering-review skill.

Review this Airflow and Python ingestion change before production. Focus on secrets, IAM, CI/CD credentials, logs, dependency risk, temp files, and idempotent writes.
```

## Example Prompts

Ready-to-use prompts and setup guides:

- [BigQuery review prompt](examples/bigquery-review-prompt.md)
- [Dataform review prompt](examples/dataform-review-prompt.md)
- [dbt review prompt](examples/dbt-review-prompt.md)
- [SQL review prompt](examples/sql-review-prompt.md)
- [Airflow review prompt](examples/airflow-review-prompt.md)
- [Python pipeline review prompt](examples/python-pipeline-review-prompt.md)
- [Streaming pipeline prompt](examples/streaming-pipeline-prompt.md)
- [Data quality prompt](examples/data-quality-prompt.md)
- [GCP cost optimization prompt](examples/gcp-cost-optimization-prompt.md)
- [Architecture review prompt](examples/architecture-review-prompt.md)
- [GCP security review prompt](examples/gcp-security-review-prompt.md)
- [Data migration to GCP prompt](examples/data-migration-prompt.md)
- [AI-ready data modeling prompt](examples/ai-ready-data-prompt.md)
- [Gemini Enterprise prompt](examples/gemini-enterprise-prompt.md)
- [Vertex AI agent prompt](examples/vertex-ai-agent-prompt.md)
- [BigQuery AI prompt](examples/bigquery-ai-prompt.md)
- [Agent cookbook patterns prompt](examples/agent-cookbook-patterns-prompt.md)
- [Skill routing guide](docs/ROUTING.md)
- [GCP infrastructure as code prompt](examples/gcp-infrastructure-iac-prompt.md)
- [GCP CI/CD & deployment prompt](examples/gcp-cicd-deployment-prompt.md)
- [GCP SRE & reliability prompt](examples/gcp-sre-reliability-prompt.md)
- [Chat setup guide (Claude.ai / ChatGPT / Gemini)](examples/chat-setup-prompt.md)
- [Chat instructions (paste-ready)](examples/chat-instructions.md)

## Design Philosophy

This skill pack is intentionally minimal and practical:

- **Correctness first.** A fast query with wrong results is worse than a slow query with right ones.
- **Surgical changes.** Touch only what is necessary. Every changed line should trace to the user's request.
- **Production safety.** Flag risks, state assumptions, and suggest validation before any change.
- **Cost awareness.** Cloud warehouses and managed orchestration have real costs - they belong in every review.
- **No over-engineering.** Simple solutions over clever ones. No abstractions for single-use code.
- **Actionable advice.** Generic recommendations without specific steps are not useful.

## Roadmap

- [x] v0.1.0: Core skill, BigQuery, Dataform, SQL, Airflow, Python, data quality, cost, architecture skills and example prompts.
- [x] v0.2.0: dbt, streaming pipelines, data observability, and data lakehouse skills.
- [x] v0.3.0: GCP security review skill — IAM, secrets, audit logging, encryption, and CI/CD pipeline security.
- [x] v0.4.0: Migration → AI pack — data migration to GCP, AI-ready data modeling, Gemini Enterprise, Vertex AI agents, BigQuery AI, and GCP docs research.
- [x] v0.4.1: Data governance, data security/privacy, and secure data engineering review skills.
- [x] v0.5.0: Platform & DevOps/SRE pack — GCP infrastructure as code (Terraform), CI/CD & deployment, and SRE reliability.
- [x] v0.5.1: Agent cookbook pattern adapter for GCP-native tool use, RAG, evals, observability, and safe deployment.
- [ ] v0.6.0: Spark / Dataproc review skill.
- [ ] v0.7.0: Example validation queries and documentation templates.

## Contributing

Contributions are welcome. Keep changes practical and focused on real data engineering work.

Good contributions:
- Improved review checklists based on production experience.
- More realistic example prompts.
- Clearer wording.
- New skills for data tools commonly used with GCP.

Please avoid adding build tools, package managers, CI pipelines, or unrelated framework scaffolding.

## License

MIT License. See [LICENSE](LICENSE).
