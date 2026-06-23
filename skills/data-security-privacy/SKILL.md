---
name: data-security-privacy
description: Use this skill when reviewing, designing, or changing controls for sensitive data, PII, customer data, financial data, health data, regulated data, data masking, tokenization, anonymization, pseudonymization, privacy-safe analytics, secure sharing, retention, deletion, consent, and data minimization. Use before exposing datasets to analysts, exporting data, joining identity data, logging payloads, building ML features, or moving data across environments.
---

# Data Security and Privacy

## Purpose

This skill helps protect sensitive data throughout data pipelines and analytics workflows. The goal is to reduce exposure, prevent accidental leakage, and preserve analytical usefulness with the least risky control that satisfies the use case.

This is not legal advice. When regulatory interpretation matters, flag the need for privacy, legal, or compliance review and still provide concrete engineering controls.

## Core Principles

- **Minimize first**: Do not ingest, store, join, expose, or log sensitive data unless the business purpose requires it.
- **Classify early**: Identify sensitive fields at ingestion, not after they spread downstream.
- **Protect by default**: Default to masked views, row policies, policy tags, and restricted exports for sensitive data.
- **Separate identities**: Keep direct identifiers separate from behavioral or analytical facts where possible.
- **Limit retention**: Keep sensitive data only as long as needed for an approved purpose.
- **Audit access**: Access to sensitive data should be logged, reviewable, and owned.
- **Validate controls**: Every control should have a way to prove it works.

## Sensitive Data Classification

Look for:

- Direct identifiers: email, phone, name, national ID, passport, customer ID, device ID, advertising ID.
- Quasi-identifiers: birth date, postal code, IP address, location, workplace, rare demographics.
- Sensitive attributes: financial, health, biometric, government, children, precise location, authentication data.
- Secrets: passwords, API keys, OAuth tokens, service account keys, private keys, session tokens.
- Derived sensitive data: risk scores, eligibility decisions, fraud labels, ML features that reveal protected attributes.

## Review Workflow

1. Identify what sensitive data exists and where it enters the system.
2. Confirm the approved business purpose and minimum required fields.
3. Map where the data is stored, transformed, joined, logged, exported, and served.
4. Choose controls: drop, hash, tokenize, mask, aggregate, row restrict, column restrict, or encrypt.
5. Check access paths: warehouse UI, service accounts, BI tools, notebooks, exports, logs, backups, and temp tables.
6. Define retention, deletion, and downstream propagation behavior.
7. Add validation checks for masking, access restrictions, audit logs, and forbidden fields.

## Control Selection

- **Do not collect**: Best option when the field is not required.
- **Drop after use**: Keep sensitive fields only in the narrow processing step that needs them.
- **Mask**: Use for analyst-facing views where partial visibility is enough.
- **Tokenize**: Use when stable joins are needed without exposing the original identifier.
- **Hash with salt or HMAC**: Use for deterministic matching only when re-identification risk is understood.
- **Aggregate**: Use when only metrics are needed; enforce minimum group sizes where re-identification is possible.
- **Row and column access controls**: Use for role-specific access in warehouses.
- **CMEK or encryption controls**: Use for regulated or high-risk data, but do not treat encryption as a substitute for access control.

## BigQuery and Warehouse Checks

- Are policy tags applied to sensitive columns?
- Are analyst-facing datasets exposed through masked or authorized views instead of base tables?
- Are row access policies used for tenant, region, or business-unit restrictions?
- Are exports to GCS restricted to approved buckets with retention and access controls?
- Are temporary tables and intermediate models free of unnecessary sensitive columns?
- Are UDFs, remote functions, notebooks, or BI extracts creating ungoverned copies?
- Are query logs and job metadata free of embedded secrets or raw payloads?

```sql
-- BigQuery: find likely sensitive columns without policy tags.
SELECT
  table_schema,
  table_name,
  column_name,
  data_type
FROM `project.dataset.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS`
WHERE policy_tags IS NULL
  AND REGEXP_CONTAINS(
    LOWER(column_name),
    r'(email|phone|ssn|national_id|passport|dob|birth|ip_address|device_id|token|password|secret)'
  )
ORDER BY table_schema, table_name, column_name;
```

## Pipeline and Logging Checks

- Never log full payloads from APIs, queues, CDC events, or rejected rows if they may contain PII or secrets.
- Redact or hash identifiers in logs unless support workflows require raw values.
- Keep quarantine tables for bad records access-restricted and retention-limited.
- Do not write sensitive data to local disk, build artifacts, test fixtures, screenshots, or notebooks.
- Ensure retries and DLQs do not duplicate sensitive payloads into less restricted systems.
- Ensure schema validation rejects unexpected sensitive fields rather than silently propagating them.

## Secure Sharing

- Share the minimum dataset, fields, rows, and time range needed.
- Prefer views, clean rooms, or aggregated extracts over raw table access.
- Add expiration to temporary shares and exports.
- Confirm recipient, purpose, owner approval, retention, deletion path, and audit logging.
- Avoid emailing CSVs or storing exports in public or broadly shared folders.
- For external sharing, require a documented data sharing agreement or approved equivalent.

## Deletion and Retention

- Define retention by data class and purpose.
- Deletion must include raw, curated, aggregate, backup, export, cache, feature store, and log copies where applicable.
- If deletion cannot be exact because data is aggregated, document why and validate that aggregates are not re-identifying.
- Do not extend retention to simplify backfills without approval from the data owner and privacy stakeholder.

## Output Format

- **Sensitive data summary**: What data is sensitive and where it flows.
- **Exposure risks**: Specific places sensitive data can leak or be overexposed.
- **Control gaps**: Missing minimization, masking, access control, retention, deletion, or audit controls.
- **Recommended minimal changes**: Concrete engineering steps with owner and location.
- **Validation**: Queries, access tests, log checks, or review steps that prove the control works.
- **Residual risk**: What remains and who should accept it.

## Things to Avoid

- Copying production PII into dev, test, notebooks, examples, or screenshots.
- Using encryption as the only privacy control.
- Hashing low-cardinality or guessable identifiers without understanding re-identification risk.
- Logging full records to debug pipeline failures.
- Granting analysts base table access when masked views satisfy the use case.
- Exporting sensitive data without owner approval, expiration, retention, and auditability.
- Treating anonymization as irreversible unless the re-identification risk has been assessed.
