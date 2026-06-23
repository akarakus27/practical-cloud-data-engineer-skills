---
name: gcp-infrastructure-iac
description: Use this skill when provisioning or reviewing GCP infrastructure as code — Terraform (and OpenTofu) for projects, IAM, BigQuery datasets, GCS buckets, Composer, Dataflow, Pub/Sub, networking, and KMS. Covers module structure, remote state, environment separation (dev/stage/prod), plan/apply safety, drift detection, and secret handling in IaC. For platform/system engineers and DevOps managing GCP data platforms.
---

# GCP Infrastructure as Code

## Purpose

This skill helps platform and DevOps engineers provision and review **GCP infrastructure as
code**, so environments are reproducible, reviewable, and recoverable. The default tool is
Terraform/OpenTofu. The goal is safe, minimal, auditable infrastructure changes — not a sprawl
of clever modules.

> Confirm current resource names, provider versions, and arguments with the `gcp-docs-research`
> skill before writing config — the Google Terraform provider and GCP resource schemas change
> often. Pair this skill with `gcp-security-review` for IAM/encryption and `gcp-cicd-deployment`
> for how IaC is applied in pipelines.

## State & Backend Checklist

- **Remote state**: Is state stored in a GCS backend bucket (not local, not committed)?
- **State locking**: Is the backend bucket configured so concurrent applies cannot corrupt state?
- **State per environment**: Does each environment (dev/stage/prod) have its own isolated state?
- **State bucket protection**: Is the state bucket versioned, access-restricted, and ideally CMEK-encrypted? State can contain secrets.
- **No secrets in state by design**: Are sensitive values sourced from Secret Manager / data sources rather than written as plaintext into state where avoidable?

## Structure & Module Checklist

- **Environment separation**: Are dev/stage/prod separated by directory or workspace, with their own variables — not a single mutable environment?
- **Module reuse**: Are repeated patterns (a dataset + IAM + lifecycle) factored into a module, but only after the second real use — not premature abstraction?
- **Pinned providers**: Are the `google` / `google-beta` provider and module versions pinned (`~>` with an upper bound), not floating to latest?
- **Variable validation**: Do input variables have types, defaults where safe, and `validation` blocks for critical inputs (region, project id, naming)?
- **Naming & labels**: Are resources consistently named and labeled (env, owner, cost-center) for cost attribution and ownership?
- **No hardcoded project ids / secrets**: Are project ids, regions, and secrets passed as variables / data sources, not hardcoded?

## Plan / Apply Safety Checklist

- **Plan before apply**: Is `terraform plan` reviewed (ideally in CI on a PR) before any apply?
- **Destroy awareness**: Does the plan show any `destroy` or `replace` on stateful resources (BigQuery datasets, GCS buckets, Cloud SQL)? These can cause data loss — confirm explicitly.
- **`prevent_destroy`**: Do stateful, hard-to-recreate resources have `lifecycle { prevent_destroy = true }`?
- **Targeted blast radius**: Are prod changes scoped and reviewed, not bundled with unrelated edits?
- **Drift detection**: Is there a scheduled `plan` (in CI) to detect manual console changes that drift from code?
- **Apply identity**: Does the apply run under a least-privilege CI service account via Workload Identity Federation — not a personal account or downloaded key?

## Common GCP Data Resources to Get Right

- **BigQuery datasets/tables**: default partition expiration, labels, access via `google_bigquery_dataset_iam_*` (authoritative vs non-authoritative — know which you use).
- **GCS buckets**: `uniform_bucket_level_access`, `public_access_prevention = "enforced"`, lifecycle rules, versioning.
- **IAM**: prefer `_iam_member` (non-authoritative) over `_iam_policy`/`_iam_binding` (authoritative) unless you intend to own the entire policy — authoritative resources silently remove out-of-band grants.
- **Composer / Dataflow / Pub/Sub**: pin versions/images, set service accounts explicitly, avoid public IPs.
- **KMS**: key rings and rotation managed in code; never recreate a key ring casually (it is effectively permanent).

## Output Format

- **Summary**: what infrastructure is being added/changed and in which environment.
- **Findings**: state, structure, safety, and security issues, ordered by blast radius.
- **Destroy/replace risks**: any resource that would be destroyed or recreated, called out explicitly.
- **Recommended changes**: the minimal config edits, with current provider doc references.
- **Validation**: the `plan` output to confirm, and how to verify after apply.

## Things to Avoid

- Local or committed state; unencrypted, unversioned state buckets.
- Authoritative IAM resources (`_iam_policy`/`_iam_binding`) when you only meant to add one grant.
- Floating provider/module versions that make `plan` non-reproducible.
- Applying directly to prod without a reviewed plan.
- Missing `prevent_destroy` on datasets, buckets, and databases — a rename can drop production data.
- Hardcoding project ids, regions, or secrets in `.tf` files.
- Building a module before there is a second real consumer.
- Writing resource arguments from memory instead of confirming the current provider schema.
