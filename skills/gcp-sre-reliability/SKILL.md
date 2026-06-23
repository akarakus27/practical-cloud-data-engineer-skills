---
name: gcp-sre-reliability
description: Use this skill for site reliability and operations of GCP data platforms — defining SLIs/SLOs and error budgets, Cloud Monitoring/Logging dashboards and alerting, on-call and incident response, runbooks, capacity/quota management, and reliability reviews for services like Cloud Run, Dataflow, Composer, and Pub/Sub. For SRE, platform, and DevOps engineers running production GCP systems. Distinct from data-observability, which monitors data correctness/freshness rather than service reliability.
---

# GCP SRE & Reliability

## Purpose

This skill helps SRE, platform, and DevOps engineers run **reliable GCP data platforms** —
defining what "healthy" means, alerting on the right signals, and responding to incidents.
The goal is meaningful reliability with low alert noise — not a wall of dashboards nobody reads.

> This is **service/infrastructure** reliability (is the system up, fast, and within budget).
> For **data** correctness and freshness, use `data-observability` — they are complementary,
> not the same. Confirm current Cloud Monitoring/Logging features with `gcp-docs-research`.

## SLI / SLO Checklist

- **User-centric SLIs**: Are SLIs measured from the user's perspective (request success rate, latency, freshness of a served table) — not just CPU/memory?
- **The four golden signals**: For each service, are latency, traffic, errors, and saturation tracked?
- **Realistic SLOs**: Is each SLO a target a real user would notice (e.g. 99.9% successful pipeline runs, 99% of queries < 5s) — not an arbitrary "five nines"?
- **Error budget**: Is there an explicit error budget, and an agreed action when it is burned (freeze risky changes, prioritize reliability work)?
- **Per-service ownership**: Does each SLO have a named owner team?

## Monitoring & Alerting Checklist

- **Alert on symptoms, not causes**: Do alerts fire on user-visible symptoms (SLO burn, failed runs) rather than every internal metric?
- **Alert actionability**: Does every alert have an owner, a severity, and a runbook? Alerts with no action are noise and get muted.
- **Burn-rate alerts**: For SLOs, are multi-window burn-rate alerts used (fast burn = page, slow burn = ticket) instead of static thresholds?
- **Log-based metrics**: Are critical error patterns turned into log-based metrics in Cloud Logging and alerted on?
- **Dashboards per service**: Is there a single dashboard per service showing the golden signals and SLO status?
- **Notification routing**: Do pages go to on-call (PagerDuty/Opsgenie), and non-urgent alerts to tickets/chat — not everything to one channel?
- **No alert on every cron**: Are scheduled jobs alerted on *failure* and *missed runs*, not on every successful run?

## Incident Response Checklist

- **Severity levels**: Are incident severities defined (what pages at 3am vs. waits for morning)?
- **On-call rotation**: Is there a sustainable on-call rotation with clear handoff and escalation?
- **Runbooks**: Does each alert link to a runbook with diagnosis steps and mitigation — not tribal knowledge?
- **Mitigate first**: Does the process prioritize restoring service (rollback, failover, scale up) before root-causing?
- **Blameless postmortems**: Are postmortems written for significant incidents, focused on systemic fixes, not individual blame?
- **Action items tracked**: Do postmortem action items get owners and get closed?

## Capacity, Quota & Cost-Reliability Checklist

- **Quota headroom**: Are GCP quotas (BigQuery slots, Dataflow workers, API rate limits, Pub/Sub throughput) monitored with alerts *before* exhaustion?
- **Autoscaling bounds**: Do Dataflow, Cloud Run, and Composer have sane min/max scaling — neither starving under load nor exploding cost on a spike?
- **Backpressure & retries**: Do consumers handle backlog growth (Pub/Sub oldest-unacked age) and retry transient failures with backoff?
- **Graceful degradation**: Does the system fail partially rather than totally (e.g. serve stale data with a warning vs. hard error)?
- **DR/recovery**: Are RTO/RPO defined for critical data, with tested restore (backups, BigQuery time travel, cross-region copies)?

## Output Format

- **Summary**: the service/platform and its current reliability posture.
- **SLI/SLO recommendation**: the few signals that actually matter for this system.
- **Alerting findings**: missing alerts, noisy alerts, alerts with no runbook.
- **Incident/ops gaps**: on-call, runbooks, postmortem, capacity risks.
- **Recommended changes**: minimal, prioritized by user impact, with doc references.
- **Validation**: how to confirm the alert/SLO works (e.g. test a burn alert).

## Things to Avoid

- Vanity SLOs ("five nines") that no one funds or that users would not notice.
- Alerting on every internal metric — noise leads to muted alerts and missed incidents.
- Alerts with no runbook and no owner.
- Static-threshold alerts where SLO burn-rate alerts are more meaningful.
- Confusing service reliability with data correctness (use `data-observability` for the latter).
- Unbounded autoscaling that turns a traffic spike into a cost incident.
- Root-causing during an active incident instead of mitigating first.
- Postmortems that assign blame instead of fixing the system.
- Discovering a quota limit only when it is hit in production.
