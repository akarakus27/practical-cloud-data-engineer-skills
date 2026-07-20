---
name: secure-data-engineering-review
description: Use this skill when reviewing or implementing secure data engineering code and pipelines, including Python ETL, Airflow DAGs, Dataform/dbt jobs, CI/CD, containerized extractors, API ingestion, Pub/Sub or Kafka consumers, BigQuery loads, secret handling, dependency hygiene, logging, temporary files, deployment permissions, and production release safety. Use before merging pipeline code, deploying ingestion jobs, adding credentials, exposing new exports, or changing service account permissions.
---

# Secure Data Engineering Review

## Purpose

This skill reviews data engineering implementation details for security risks that can become incidents: leaked credentials, overprivileged jobs, unsafe logs, uncontrolled exports, dependency risks, and non-idempotent writes that corrupt sensitive data.

The goal is minimal, production-safe remediation that preserves pipeline behavior.

## Review Workflow

1. Identify the execution surface: local script, Airflow, Cloud Run, Dataflow, Composer, CI/CD, dbt, Dataform, notebook, or scheduled query.
2. Identify identities used by humans, CI/CD, orchestration, and runtime jobs.
3. Trace data movement from source to destination, including logs, temp files, exports, DLQs, retries, and backups.
4. Check secrets, IAM, dependency supply chain, input validation, logging, network egress, and deployment safety.
5. Propose the smallest safe fix and include validation steps.

## Adversarial review protocol (run for anything production-facing)

A flat checklist finds what it lists and misses what it doesn't. For a real release gate, run the
three passes below in order. They are deliberately adversarial: the first pass *tries to break the
pipeline*, the second asks whether existing controls actually stop that, the third independently
decides what is real and what to fix first. Keep each pass separate — do not let "we have a
control for that" (pass 2) suppress finding the attack in the first place (pass 1).

1. **Attack pass (red).** Assume the role of someone — external attacker, malicious insider, or a
   careless future maintainer — trying to exfiltrate data, escalate privilege, or corrupt the
   warehouse. Enumerate concrete *exploit chains*, not abstract risks: "extractor SA has
   `roles/bigquery.dataEditor` on all datasets → if the container is compromised via a poisoned
   dependency, it can rewrite any table." List the chains the flat checklist would not surface.
2. **Defense pass (blue).** For each chain, find the control that already blocks or contains it —
   least-privilege SA, Secret Manager, VPC-SC, network egress rules, idempotent writes, retention.
   State honestly whether the control fully stops the chain, only narrows it, or is absent. A
   chain with no real control is a live finding; a chain stopped by an existing control is noted
   as defended (and worth a regression test so it stays that way).
3. **Audit pass (auditor).** Step back from both. De-duplicate, discard the theoretical
   (un-exploitable in this environment), and rank the survivors by *blast radius × likelihood*.
   Produce the prioritized finding list. This pass owns the final severity calls so red doesn't
   inflate and blue doesn't dismiss.

Use the flat checklists below as the knowledge base each pass draws on. The protocol decides
*how* to look; the checklists are *what* to look for.

## Secrets and Credentials

- No passwords, API keys, tokens, private keys, connection strings, or service account JSON files in source code.
- No credentials in DAG files, dbt profiles committed to repo, SQLX files, Docker images, test fixtures, or notebook outputs.
- Retrieve secrets at runtime from a managed secret store.
- Prefer Workload Identity Federation, metadata server credentials, or short-lived tokens over long-lived keys.
- Redact secrets from logs, exceptions, metrics labels, command arguments, and error reporting.
- Rotate any exposed credential and remove it from history if a leak is found.

## IAM and Runtime Identity

- Use one service account per workload or trust boundary.
- Avoid primitive `Owner`, `Editor`, and broad admin roles for pipeline runtimes.
- CI/CD deploy identity should deploy infrastructure, not read production data unless required.
- Runtime identity should access only the specific sources, sinks, secrets, topics, buckets, and datasets it needs.
- Separate dev, staging, and production identities and projects where possible.
- Validate permissions with an actual dry run or least-privilege test before production release.

## Input and Schema Safety

- Validate external API responses, files, messages, and CDC events before loading.
- Reject or quarantine unexpected columns instead of silently propagating sensitive fields.
- Use explicit schemas for warehouse loads; avoid blind autodetect in production unless controlled.
- Validate file names, paths, object names, and table names before using them in commands or queries.
- Parameterize SQL and API calls where user or external input is involved.
- Treat malformed records as data quality events, not as reasons to dump full payloads into logs.

## Logging and Observability Safety

- Log run IDs, row counts, table names, partition dates, and error categories.
- Do not log raw records, full API payloads, authorization headers, cookies, tokens, or PII.
- Use structured logs with redaction at the boundary.
- Add failure signals without exposing sensitive data: failure count, rejected count, DLQ count, freshness lag, and destination.
- Ensure alert payloads and incident tickets do not include sensitive values.

## Data Movement and Storage

- Temporary buckets, temp tables, quarantine tables, and DLQs must have restricted access and retention.
- Avoid local disk for sensitive data. If unavoidable, use short-lived files, secure permissions, and cleanup.
- Restrict exports to approved destinations. Public buckets or broad shared drives are critical findings.
- Use lifecycle policies for staging files and temporary extracts.
- Confirm cross-region movement, external sharing, and egress are intentional and approved.

## Airflow, dbt, and Dataform Checks

- Airflow DAGs should not fetch secrets or perform heavy work at parse time.
- Airflow connections should use a secret backend where available.
- DAG retries must be idempotent and should not duplicate data.
- dbt and Dataform should use `ref()` or `source()` instead of hardcoded production identifiers where possible.
- Incremental models must preserve unique keys, watermark filters, and late-arriving data handling.
- Build logs should not reveal credentials, raw PII, or full failed records.

## CI/CD and Dependency Hygiene

- Pin dependencies and review lockfile changes.
- Use vulnerability scanning for containers and dependencies when available.
- Do not run untrusted scripts from the internet in deployment pipelines.
- CI/CD should use short-lived credentials and least privilege.
- Protect production deployment branches and require review for infrastructure, IAM, and secret changes.
- Avoid printing environment variables or command traces that include secrets.

## Production Release Gate

Before release, confirm:

- No hardcoded secrets or credential files.
- Least-privilege service account is documented.
- Sensitive fields are minimized, masked, or access-controlled.
- Logs and alerts are redacted.
- Loads and writes are idempotent across retries and reruns.
- Temporary data has retention and restricted access.
- Validation includes row counts, schema checks, and access-control checks.
- Rollback or disable path is known.

## Output Format

When the adversarial protocol was run, lead with the exploit chains so severity is traceable to a
concrete attack, then the standard severity buckets:

- **Exploit chains (attack → defense → verdict)**: For each chain, the attack path, the existing
  control and whether it fully stops / narrows / misses it, and the auditor's final verdict
  (live / defended / theoretical).
- **Critical findings**: Hardcoded secrets, public exports, broad production permissions, raw PII logs, or unsafe credential handling.
- **High findings**: Missing runtime identity separation, unbounded exports, unredacted DLQs, unsafe CI/CD credentials, or non-idempotent sensitive writes.
- **Medium findings**: Missing retention on temp data, weak dependency hygiene, incomplete schema validation, or overly broad read access.
- **Defended (keep a regression test)**: Chains an existing control already stops — recorded so a future change doesn't silently remove the control.
- **Suggested minimal changes**: Exact file, config, IAM, logging, or pipeline changes.
- **Validation checklist**: Commands, tests, dry runs, access checks, and log checks to prove the fix.

## Things to Avoid

- Letting the defense pass suppress the attack pass — "we have a control" must not stop you from naming the exploit chain first.
- Reporting theoretical risks the audit pass should have discarded, burying the live findings under noise.
- Inflating severity from the attack pass without the auditor's blast-radius × likelihood ranking.
- Recommending a rewrite when a scoped credential, access, or logging fix solves the risk.
- Moving secrets from code into plain environment variables without a managed secret source.
- Adding retries to non-idempotent writes without idempotency keys or safe upserts.
- Dumping rejected records into logs to simplify debugging.
- Granting broad permissions because a pipeline failed once.
- Treating dev and test data as safe when it is copied from production.
