# Gemini Enterprise Prompt

Use this prompt to build a grounded enterprise search/agent experience on Gemini Enterprise over your AI-ready GCP data.

```text
Use the gemini-enterprise skill. Use the gcp-docs-research skill to confirm current product names, connector availability, and GA/Preview status before giving steps.

I want business users to ask questions and get answers grounded in our company data.

Context:
- Data source: [Cloud Storage / BigQuery / SaaS connector — which system]
- Data is AI-ready: [yes/no — was ai-ready-data-modeling done? chunking, source URIs, ACL metadata, freshness]
- Users & permissions: [single audience, or different access levels per user]
- Grounding sources allowed: [internal data only / also web / also Maps]
- Use case: [internal knowledge search, support, policy Q&A, etc.]

Please return:
- What we are building (data store + grounding + agent scope)
- Configuration steps with current GCP doc references
- Access-control plan (how per-user permissions are enforced end to end)
- Evaluation plan (golden Q&A, citation checks, ACL leak test)
- Cost & refresh notes
```
