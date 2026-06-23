# GCP SRE & Reliability Prompt

Use this prompt to define SLOs, alerting, and incident response for a GCP data platform or service.

```text
Use the gcp-sre-reliability skill. Use the gcp-docs-research skill to confirm current Cloud Monitoring/Logging features before giving steps.

Help me make this GCP service/platform reliable to operate.

Context:
- Service(s): [Cloud Run / Dataflow / Composer / Pub/Sub / BigQuery serving / pipeline]
- User-visible expectation: [latency, success rate, data freshness the user cares about]
- Current monitoring: [dashboards, alerts that exist today, and how noisy they are]
- On-call: [is there a rotation? runbooks? escalation?]
- Recent pain: [outage, alert fatigue, quota hit, slow recovery, etc.]

Please return:
- Summary of the current reliability posture
- The few SLIs/SLOs that actually matter for this system, with an error-budget policy
- Alerting findings (missing alerts, noisy alerts, alerts with no runbook)
- Incident/ops gaps (on-call, runbooks, postmortems, capacity/quota risks)
- Recommended minimal changes, prioritized by user impact, with doc references
- How to validate an alert/SLO actually works
```
