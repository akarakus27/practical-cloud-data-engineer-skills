---
name: gcp-security-review
description: Use this skill when reviewing or designing security for GCP data platforms — including IAM least privilege, service account hygiene, Secret Manager integration, BigQuery column/row-level security, VPC Service Controls, audit logging, CMEK encryption, Workload Identity Federation, and CI/CD pipeline security. Use when adding auth to a pipeline, reviewing credentials handling, or evaluating a data platform's security posture.
---

# GCP Security Review

## Purpose

This skill helps Claude Code identify practical security risks and improvements in GCP data platforms. The goal is to find real vulnerabilities and misconfigurations — not to produce a compliance checklist nobody reads. Every finding should have a concrete remediation step.

Security is not a separate phase. It belongs in every pipeline, every DAG, every SQL model, and every architecture decision.

For a production posture review, run the **adversarial three-pass protocol** (attack → defense →
audit) defined in `secure-data-engineering-review`, using the checklists below as the knowledge
base. In short: first enumerate concrete exploit chains across IAM, secrets, network, and exports
(e.g. "extractor SA has project-level `dataEditor` → a poisoned dependency can rewrite any
dataset"); then map each chain to the control that should stop it (VPC-SC, least-privilege SA,
CMEK, authorized views); then independently rank survivors by blast radius × likelihood. The flat
checklists tell you *what* to look for; the protocol decides *how* to look so you catch the chains
a checklist alone misses.

## IAM & Least Privilege Checklist

- **Service account per workload**: Does each pipeline, DAG, or job use its own dedicated service account? Shared service accounts are a blast radius multiplier.
- **No editor/owner roles**: Are any service accounts or users granted `roles/editor` or `roles/owner`? These are almost never appropriate for workloads.
- **Predefined roles over primitive roles**: Is `roles/bigquery.dataViewer` used instead of `roles/bigquery.admin` where only reads are needed?
- **Custom roles for fine-grained control**: Where predefined roles grant too many permissions, are custom roles defined?
- **Unused permissions**: Are service accounts granted permissions they never use? Use IAM Recommender to identify.
- **Human access**: Are humans using their own identities (not shared service accounts) to access GCP resources?
- **Key-less authentication**: Is Workload Identity Federation used for external systems (GitHub Actions, Jenkins, Terraform Cloud) instead of downloaded service account JSON keys?
- **Service account key inventory**: Are there any long-lived service account JSON keys in use? Every key is a credential leak risk.

```bash
# List all service account keys in a project - flag any with age > 90 days
gcloud iam service-accounts list --format="value(email)" | while read sa; do
  gcloud iam service-accounts keys list --iam-account="$sa" \
    --format="table(name.basename(), validAfterTime, keyType)" 2>/dev/null
done
```

## Secret & Credential Handling Checklist

- **No hardcoded secrets**: Are credentials, API keys, passwords, project IDs, or connection strings hardcoded in source code, DAG files, or SQLX models?
- **Secret Manager as the single source**: Are all secrets stored in GCP Secret Manager with version management?
- **Airflow connections via Secret Manager backend**: Is the Airflow Secret Manager backend configured instead of storing connection passwords in the Airflow metadata database?
- **dbt profiles.yml**: Is `profiles.yml` using environment variables or Secret Manager references rather than plaintext credentials?
- **Python pipelines**: Are pipelines using `google-cloud-secret-manager` to retrieve credentials at runtime, not at build time?
- **Environment variable injection**: Are secrets injected as environment variables in Cloud Run, Dataflow workers, or Composer environment variables — never in image layers or source code?
- **Rotation policy**: Are secrets rotated on a defined schedule? Are old versions disabled after rotation?

```python
# Correct: retrieve secret at runtime
from google.cloud import secretmanager

def get_secret(project_id: str, secret_id: str, version: str = "latest") -> str:
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project_id}/secrets/{secret_id}/versions/{version}"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")
```

## BigQuery Security Checklist

- **Dataset-level IAM**: Are IAM bindings applied at the dataset level rather than the project level where possible?
- **Column-level security**: Is column-level access control (policy tags via Data Catalog) applied to PII, financial, or regulated columns?
- **Row-level security**: Are row access policies defined for multi-tenant datasets where different users should see different subsets?
- **Authorized views**: Are cross-dataset queries using authorized views instead of granting direct dataset access?
- **VPC Service Controls**: Is BigQuery included in a VPC Service Control perimeter for projects handling sensitive data?
- **Audit logging**: Is `DATA_READ` and `DATA_WRITE` audit logging enabled for BigQuery (not just `ADMIN_ACTIVITY`)?
- **External connections**: Are BigQuery Omni or external table connections scoped to the minimum required permissions?
- **Export controls**: Are exports to GCS restricted to approved buckets via IAM conditions or organization policies?

```sql
-- List tables with no column-level policy tags applied (potential PII exposure)
SELECT
  table_catalog,
  table_schema,
  table_name,
  column_name,
  data_type
FROM `project.dataset.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS`
WHERE policy_tags IS NULL
  AND LOWER(column_name) IN (
    'email', 'phone', 'ssn', 'dob', 'date_of_birth',
    'credit_card', 'ip_address', 'user_id', 'national_id'
  )
ORDER BY table_schema, table_name, column_name;
```

## Network & Perimeter Security Checklist

- **VPC Service Controls**: Are sensitive projects (data warehouse, analytics, ML) protected by a VPC Service Control perimeter to prevent data exfiltration?
- **Private Google Access**: Do GCE instances, Dataflow workers, and Composer nodes use Private Google Access rather than public IPs to reach GCP APIs?
- **Authorized networks**: Are Cloud SQL, Bigtable, and other managed database authorized networks restricted to known CIDR ranges?
- **Dataflow worker network**: Are Dataflow workers deployed into a private subnet without external IPs?
- **GCS bucket public access**: Are all data buckets explicitly set to prevent public access (`publicAccessPrevention: enforced`)?
- **Uniform bucket-level access**: Is uniform bucket-level access enabled on all GCS buckets (disables legacy per-object ACLs)?

## Encryption Checklist

- **Default encryption**: GCP encrypts data at rest by default — confirm this is not being disabled anywhere.
- **CMEK (Customer Managed Encryption Keys)**: For regulated data, are BigQuery datasets, GCS buckets, and Pub/Sub topics encrypted with CMEK via Cloud KMS?
- **Key rotation**: Are KMS keys configured for automatic rotation (90-day or 365-day schedule)?
- **In-transit encryption**: Are all API calls and data transfers using TLS 1.2+? Are there any plaintext HTTP endpoints?
- **Dataflow shuffle encryption**: Is Dataflow shuffle encryption enabled for jobs processing sensitive data?

## Audit Logging Checklist

- **Admin Activity logs**: Always enabled by default — confirm they are not being excluded in log sinks.
- **Data Access logs**: Are `DATA_READ` and `DATA_WRITE` audit logs explicitly enabled for BigQuery, GCS, and Secret Manager? They are off by default.
- **Log retention**: Are audit logs exported to a long-term sink (GCS bucket or BigQuery dataset) for retention beyond the default 30-400 day window?
- **Log sink immutability**: Is the audit log export bucket set to object retention or WORM policy to prevent tampering?
- **Alert on anomalies**: Are Cloud Monitoring alerts configured for suspicious IAM changes, unexpected data exports, or large query volumes?

```bash
# Enable Data Access audit logs for BigQuery and Secret Manager
gcloud projects get-iam-policy PROJECT_ID --format=json > policy.json
# Add auditConfigs for bigquery.googleapis.com and secretmanager.googleapis.com
# with DATA_READ and DATA_WRITE log types, then:
gcloud projects set-iam-policy PROJECT_ID policy.json
```

## CI/CD & Deployment Security Checklist

- **Workload Identity Federation**: Are GitHub Actions, Cloud Build, or other CI/CD systems using Workload Identity Federation rather than downloaded service account keys?
- **Short-lived tokens**: Are deployment pipelines using short-lived tokens (1-hour max) rather than long-lived keys?
- **Least privilege for CI/CD**: Does the deployment service account have only the permissions needed to deploy — not to read production data?
- **Secret scanning**: Is the repository configured with secret scanning (GitHub Advanced Security, pre-commit hooks, or truffleHog) to catch accidentally committed secrets?
- **Dependency pinning**: Are Python, npm, and other dependencies pinned to specific versions with hash verification to prevent supply chain attacks?
- **Image scanning**: Are container images scanned for known CVEs before deployment (Artifact Registry vulnerability scanning)?

```yaml
# GitHub Actions: Workload Identity Federation (no JSON key)
- name: Authenticate to GCP
  uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: 'projects/123/locations/global/workloadIdentityPools/my-pool/providers/my-provider'
    service_account: 'deploy-sa@project.iam.gserviceaccount.com'
```

## Airflow / Composer Security Checklist

- **Secret Manager backend**: Is Airflow configured to use Secret Manager for connection passwords and variables?
- **No credentials in DAG code**: Are DAG files free of hardcoded passwords, project IDs, or API keys?
- **Connection encryption**: Are Airflow connections stored encrypted (Fernet key configured)?
- **Web UI access**: Is the Composer web UI restricted to authorized users via IAP (Identity-Aware Proxy)?
- **DAG repo access**: Is the DAGs bucket (GCS) restricted to the Composer service account and deployment pipeline only?
- **Worker service account**: Does the Airflow worker service account have only the permissions needed by the DAGs it runs?

## Output Format

- **Critical findings**: Hardcoded secrets, overprivileged service accounts, public buckets, missing audit logs — these need immediate remediation.
- **High findings**: Missing CMEK on regulated data, no Workload Identity Federation, no VPC Service Controls on sensitive projects.
- **Medium findings**: IAM roles broader than needed, no secret rotation policy, missing column-level security on PII.
- **Informational**: Best practices not yet implemented but not an active risk.

For each finding:
- **What**: The specific misconfiguration or gap.
- **Where**: The resource, project, or code location.
- **Risk**: What an attacker or insider could do with this misconfiguration.
- **Remediation**: The exact command, config change, or code fix needed.
- **Validation**: How to confirm the fix is in place and working.

## Things to Avoid

- Flagging GCP's default encryption as a finding — it is always on and not a gap.
- Recommending security controls that break the pipeline's functionality without providing a working alternative.
- Treating all PII the same — financial data, health data, and email addresses have different regulatory requirements and risk levels.
- Focusing only on network perimeter security while ignoring IAM, secrets, and audit logging — data breaches in cloud environments are usually caused by misconfigured IAM, not network intrusion.
- Recommending service account key rotation as a solution — the real fix is to eliminate service account keys entirely using Workload Identity or metadata server credentials.
- Suggesting disabling audit logging to reduce costs — audit log costs are small; the cost of a data breach is not.
