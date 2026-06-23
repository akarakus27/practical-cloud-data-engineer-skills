# GCP Security Review Prompt

Use this template to trigger a security review of your GCP data platform components.

---

## Review IAM and service account configuration

```text
Use the gcp-security-review skill.

Review the IAM configuration for our GCP data platform project. Focus on:
- Service account permissions and whether any have editor/owner roles
- Whether service account JSON keys are in use and how old they are
- Whether Workload Identity Federation is used for CI/CD
- Any humans or workloads sharing service accounts

Project: [your-project-id]
```

---

## Review a Python pipeline for credential handling

```text
Use the gcp-security-review skill.

Review this Python ETL pipeline for security issues. Focus on:
- Hardcoded credentials, project IDs, or connection strings
- Whether secrets are retrieved securely at runtime
- Whether the service account used has appropriate permissions

[paste pipeline code here]
```

---

## Review an Airflow DAG for security issues

```text
Use the gcp-security-review skill.

Review this Airflow DAG for security misconfigurations. Check:
- Whether credentials are hardcoded in the DAG
- Whether Secret Manager backend is used for connections
- Whether the worker service account is appropriately scoped

[paste DAG code here]
```

---

## Review BigQuery dataset for access controls

```text
Use the gcp-security-review skill.

Review our BigQuery dataset configuration for data access risks. Focus on:
- Whether column-level security (policy tags) is applied to PII columns
- Whether row-level access policies are needed for multi-tenant data
- Whether audit logging (DATA_READ, DATA_WRITE) is enabled
- Whether dataset IAM grants are appropriately scoped

Dataset: [project.dataset]
Known PII columns: [list columns]
```

---

## Full security posture review

```text
Use the gcp-security-review skill.

Perform a full security review of our GCP data platform. Our stack includes:
- BigQuery for data warehousing
- Cloud Composer (Airflow) for orchestration
- Dataflow for streaming ingestion
- GCS for raw data storage
- Python pipelines deployed on Cloud Run

Known concerns:
- We are using service account JSON keys for some legacy pipelines
- We have not enabled Data Access audit logging yet
- We have not implemented column-level security on PII columns

Prioritize findings by severity and give concrete remediation steps for each.
```

---

## CI/CD pipeline security review

```text
Use the gcp-security-review skill.

Review our CI/CD deployment pipeline for GCP security issues. Focus on:
- Whether service account keys are stored as CI secrets vs Workload Identity Federation
- Whether the deployment service account has production data access it should not have
- Whether dependencies are pinned and scanned for vulnerabilities
- Whether secret scanning is configured in the repository

[paste relevant GitHub Actions / Cloud Build config here]
```
