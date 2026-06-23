# GCP Infrastructure as Code Prompt

Use this prompt to provision or review GCP infrastructure as code (Terraform/OpenTofu) for a data platform.

```text
Use the gcp-infrastructure-iac skill. Use the gcp-docs-research skill to confirm current provider versions and resource arguments before writing config.

Help me review/write Terraform for GCP infrastructure.

Context:
- Resources: [BigQuery datasets / GCS buckets / Composer / Dataflow / Pub/Sub / IAM / KMS / networking]
- Environments: [dev / stage / prod — how they are separated today]
- State backend: [GCS bucket? locking? per-environment?]
- Who applies: [CI service account via WIF / personal account / unknown]
- Concern: [new resource, refactor to modules, drift, a risky destroy/replace, etc.]

[paste relevant .tf here, or describe the desired infrastructure]

Please return:
- Summary of what changes and in which environment
- Findings (state, structure, safety, security), ordered by blast radius
- Any destroy/replace risk on stateful resources, called out explicitly
- Recommended minimal config changes, with current provider doc references
- Validation (the plan to confirm, and how to verify after apply)
```
