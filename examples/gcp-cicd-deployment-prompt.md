# GCP CI/CD & Deployment Prompt

Use this prompt to design or review a CI/CD pipeline that deploys a GCP data platform safely.

```text
Use the gcp-cicd-deployment skill. Use the gcp-docs-research skill to confirm current product names and auth mechanisms before giving steps.

Help me design/review the deployment pipeline for our GCP data platform.

Context:
- CI system: [Cloud Build / GitHub Actions / GitLab CI]
- What is deployed: [Terraform / Dataform / dbt / Composer DAGs / Dataflow templates / Cloud Run service]
- Environments: [dev → stage → prod; how promotion works today]
- Auth: [Workload Identity Federation / downloaded SA key / unknown]
- Pain point: [no rollback, manual prod steps, drift, slow pipeline, secrets in logs, etc.]

[paste pipeline config here, or describe the current process]

Please return:
- Summary of the pipeline shape
- Findings (auth, promotion, rollback, verification), ordered by risk
- Recommended minimal pipeline changes, with current doc references
- A concrete rollback plan for this deployment
- Post-deploy validation checks that confirm success
```
