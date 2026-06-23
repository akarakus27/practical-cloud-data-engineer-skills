---
name: gcp-cicd-deployment
description: Use this skill when designing or reviewing CI/CD and deployment for GCP data platforms — Cloud Build, GitHub Actions, GitLab CI, Cloud Deploy, and Artifact Registry. Covers pipeline stages (lint, test, plan, deploy), environment promotion (dev→stage→prod), deployment strategies, keyless auth (Workload Identity Federation), rollback, and deploying data assets (Dataform, dbt, Composer DAGs, Dataflow templates, Terraform). For platform/system engineers and DevOps.
---

# GCP CI/CD & Deployment

## Purpose

This skill helps platform and DevOps engineers build and review **deployment pipelines** for
GCP data platforms — getting code, infrastructure, and data assets to production safely and
repeatably. The goal is automated, reviewable, reversible deployments — not a manual `gcloud`
ritual that only one person knows.

> Confirm current product names, builder images, and auth mechanisms with `gcp-docs-research`.
> Pair with `gcp-infrastructure-iac` (what gets applied), `gcp-security-review` (keyless auth,
> least privilege), and `secure-data-engineering-review` (pipeline code safety).

## Pipeline Stages (typical order)

1. **Lint / static checks** — format, lint, `terraform validate`, SQL/SQLX compile, type checks.
2. **Unit & integration tests** — run on PR; fail fast before anything deploys.
3. **Plan / dry run** — `terraform plan`, `dataform compile`, `dbt build --target ci` against an isolated CI dataset.
4. **Manual approval gate** — required before prod (and often before stage).
5. **Deploy** — apply infra / publish DAGs / run Dataform release / register Dataflow template.
6. **Post-deploy verification** — smoke checks, freshness/row-count probes, health endpoints.

## Auth & Security Checklist

- **Keyless auth**: Does CI authenticate via **Workload Identity Federation**, not a downloaded service account JSON key?
- **Least-privilege deploy SA**: Does the deploy service account have only deploy permissions — not read access to production data?
- **Per-environment identities**: Do dev/stage/prod deploys use separate service accounts with separate permissions?
- **Short-lived tokens**: Are credentials short-lived (≤1h), not long-lived keys?
- **Secret handling**: Are secrets pulled from Secret Manager at deploy time, never printed in logs or baked into images?
- **Protected branches**: Is prod deploy gated on protected branches, required reviews, and required status checks?

## Environment Promotion Checklist

- **Promote the same artifact**: Is the *same* tested artifact/image promoted dev→stage→prod, rather than rebuilt per environment?
- **Config, not code, varies**: Do environments differ only by configuration (project id, dataset, scale), not by divergent code paths?
- **Stage mirrors prod**: Is stage close enough to prod (data shape, IAM, scale) to catch issues before prod?
- **No manual prod edits**: Are out-of-band console/`gcloud` changes to prod forbidden (they cause drift — see `gcp-infrastructure-iac`)?

## Deployment Strategy & Rollback Checklist

- **Rollback path defined**: Can the last good version be restored quickly (previous image tag, Terraform revert + plan, redeploy prior DAG/Dataform release)?
- **Stateful caution**: Are schema/data migrations forward-compatible and separated from code deploys, so rollback does not corrupt data?
- **Progressive rollout where it fits**: For serving services (Cloud Run), is a canary/gradual rollout used with monitoring before full traffic?
- **Idempotent deploys**: Does re-running a deploy produce the same result (no duplicate resources, no double-applied migration)?
- **Post-deploy probe**: Is there an automated check that the deploy actually works (not just that the command exited 0)?

## Deploying Data Assets (specifics)

- **Dataform**: deploy via a release/workflow invocation against the target environment; do not hand-run in the console for prod.
- **dbt**: `dbt build` (models + tests together) against the prod target; fail the deploy on test failure.
- **Composer/Airflow**: sync DAGs to the DAGs GCS bucket via pipeline only; never edit DAGs in the bucket by hand.
- **Dataflow**: build and version Flex/classic templates in Artifact Registry/GCS; deploy by template version, not ad-hoc job submission.
- **Terraform**: plan on PR, apply on merge to the environment branch, under the deploy SA.

## Output Format

- **Summary**: what is being deployed and the pipeline shape.
- **Findings**: auth, promotion, rollback, and verification gaps, ordered by risk.
- **Recommended changes**: minimal pipeline edits, with current doc references.
- **Rollback plan**: how to revert this deployment safely.
- **Validation**: the post-deploy checks that confirm success.

## Things to Avoid

- Downloaded service account JSON keys in CI — use Workload Identity Federation.
- A deploy SA that can also read production data.
- Rebuilding artifacts per environment instead of promoting the tested one.
- Manual console/`gcloud` changes to prod that drift from code.
- Deploys with no rollback path, especially around schema/data migrations.
- Treating exit code 0 as success with no post-deploy verification.
- Hand-deploying DAGs, Dataform, or Dataflow to prod outside the pipeline.
- Printing secrets in build logs.
