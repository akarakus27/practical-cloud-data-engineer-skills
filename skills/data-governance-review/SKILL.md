---
name: data-governance-review
description: Use this skill when reviewing or designing data governance for data platforms, warehouses, lakehouses, analytics products, and pipelines. Use it for ownership, stewardship, cataloging, metadata, lineage, retention, access review, data contracts, policy enforcement, regulatory readiness, and governance operating model questions. Especially useful before exposing new datasets, onboarding new domains, changing retention, sharing data externally, or promoting a pipeline to production.
---

# Data Governance Review

## Purpose

This skill reviews whether data is owned, documented, controlled, retained, and operated safely. The goal is practical governance that reduces production risk without creating a process nobody follows.

Governance is not the same as security. Security controls who can access data. Governance defines what the data means, who owns it, how long it lives, who may use it, and how changes are approved.

## Governance Scope

- **Ownership**: Every critical dataset, pipeline, dashboard, and data product has a named business owner and technical owner.
- **Catalog and metadata**: Tables have descriptions, column definitions, tags, classifications, update cadence, and known caveats.
- **Lineage**: Upstream sources and downstream consumers are discoverable before changing a model or schema.
- **Retention and lifecycle**: Raw, staging, curated, and temporary data have retention policies that match business and regulatory needs.
- **Access governance**: Access is granted through groups or roles, reviewed periodically, and removed when no longer needed.
- **Data contracts**: Producers and consumers agree on schema, grain, freshness, breaking-change policy, and communication path.
- **Policy enforcement**: Sensitive data classifications map to concrete controls such as masking, policy tags, row policies, and audit logs.
- **Change management**: Breaking changes have impact analysis, migration path, validation, and rollback notes.

## Review Workflow

1. Identify the data product, table, pipeline, or platform being reviewed.
2. Confirm the intended users, business purpose, output grain, and criticality.
3. Map upstream sources and downstream consumers.
4. Classify the data: public, internal, confidential, restricted, regulated, or PII.
5. Check ownership, catalog metadata, retention, access process, and change controls.
6. Flag concrete governance gaps and propose minimal controls that fit the team's maturity.
7. Include validation steps so owners can prove the control exists.

## Ownership Checklist

- Is there a named business owner for data meaning and acceptable use?
- Is there a named technical owner for pipeline reliability and schema changes?
- Does every production table have an owner, SLA, runbook, and escalation path?
- Are ownership changes part of employee transfer and offboarding workflows?
- Are orphaned datasets, dashboards, buckets, or scheduled queries identified and retired?

## Catalog and Metadata Checklist

- Are table and column descriptions populated for production datasets?
- Are sensitive columns tagged consistently?
- Is the expected grain documented, such as one row per order per day?
- Are freshness expectations, update cadence, and timezone assumptions documented?
- Are known data quality limitations visible to consumers?
- Is there a canonical source for business definitions, not conflicting definitions across dashboards?

## Lineage and Change Control

- Before changing a model, identify direct downstream tables, dashboards, exports, ML features, and operational consumers.
- Treat schema removals, type changes, grain changes, and semantic changes as breaking changes.
- Require a migration plan for breaking changes: parallel field/table, consumer notice, cutover date, and rollback path.
- Prefer versioned curated datasets or views when consumers need stability.
- Do not rename tables, columns, or models silently.

## Retention and Lifecycle

- Define retention separately for raw, staging, curated, aggregate, temporary, and backup data.
- Use table expiration, partition expiration, and GCS lifecycle rules for temporary or aging data.
- Keep raw data only as long as replay, audit, or regulatory needs justify it.
- Ensure deletion policies include derived datasets, exports, caches, and BI extracts.
- For regulated or personal data, confirm legal basis and deletion requirements before extending retention.

## Access Governance

- Grant access through groups, not individual ad hoc bindings, where possible.
- Use least privilege and scoped access at dataset, table, view, row, or column level.
- Review access periodically for restricted and business-critical datasets.
- Require owner approval for access to confidential, restricted, PII, financial, health, or customer data.
- Log and review exceptional access, emergency access, and external sharing.
- Remove access during offboarding and role changes.

## Data Contracts

For important producer/consumer boundaries, define:

- Owner and contact.
- Schema and column meanings.
- Primary key or expected grain.
- Freshness SLA and delivery window.
- Allowed lateness and backfill behavior.
- Breaking-change notice period.
- Data quality expectations and severity.
- Recovery and replay process.

## Output Format

- **Governance summary**: What is being governed and why it matters.
- **Ownership gaps**: Missing or unclear business and technical ownership.
- **Metadata and lineage gaps**: Missing definitions, tags, lineage, or contract details.
- **Retention and access risks**: Where data is kept too long, shared too broadly, or not reviewed.
- **Suggested minimal controls**: Specific owner, catalog, policy, table, IAM, or process changes.
- **Validation checklist**: How to confirm the governance control is in place.

## Things to Avoid

- Creating governance theater: policies with no owner, no enforcement, and no validation.
- Treating cataloging as complete when tables lack meaningful column definitions.
- Changing retention without confirming legal, business, and recovery requirements.
- Granting broad project-level access when dataset, table, view, row, or column controls would work.
- Approving external data sharing without classification, contract, expiration, audit logs, and owner approval.
- Using governance to block all change instead of making safe change possible.
