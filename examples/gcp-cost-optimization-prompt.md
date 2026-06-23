# GCP Cost Optimization Prompt

Use this prompt when you want Claude Code to identify cost optimization opportunities in a GCP data platform.

```text
Use the gcp-cost-optimization skill.

Please review the following for GCP data platform cost optimization opportunities.

Context:
- Primary services in use: [BigQuery, Composer, Dataflow, GCS, Pub/Sub, Cloud Run, etc.]
- Known cost concerns: [BigQuery query costs, storage growth, Dataflow always-on jobs, etc.]
- Current monthly spend (approximate): [optional, helps prioritize]
- Team size and usage pattern: [number of engineers, analysts, dashboards, scheduled pipelines]
- Current optimization already in place: [partitioning, clustering, lifecycle policies, etc.]

Please review:
1. BigQuery: query cost, partition pruning, clustering, SELECT *, table scan patterns, scheduled query frequency.
2. Storage: GCS lifecycle policies, table expiration, long-term storage eligibility, duplicate or orphaned files.
3. Compute: Composer environment sizing, Dataflow job efficiency, Cloud Run / Cloud Function invocation patterns.
4. Quick wins: low-effort changes that have meaningful impact.
5. Structural improvements: changes that require more work but address the largest cost drivers.

For each finding, provide:
- What to check to confirm the cost driver.
- The specific recommended change.
- The risk of making the change.
- How to validate the optimization worked.
```
