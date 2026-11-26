# 📦 GTM Engineering Portfolio Projects

**Ship 3–5 public repos, not one monolithic resume project.** The hiring signal is a small set of *finished, documented* builds — each with a README written like a case study: the problem, the stack, and **the number you moved**. This folder is the index; the full briefs (Problem · Stack · Milestones · What it proves · Stretch) live in [`roadmap/07-portfolio-projects.md`](../roadmap/07-portfolio-projects.md).

## The six canonical briefs

Quick index — each links to the **full brief** (Problem · Stack · Milestones · What it proves · Stretch) in [`roadmap/07`](../roadmap/07-portfolio-projects.md).

### 1 · Waterfall Enrichment Pipeline
**Clay + Apollo + ZoomInfo + n8n** — proves the credit economy, dedup-before-enrich, conditional gating, and verification-before-send. → [full brief](../roadmap/07-portfolio-projects.md#1--waterfall-enrichment-pipeline)

### 2 · AI Personalisation Demo
**Lovable/Bolt + OpenAI** — proves strict-mode outputs, grounding, anti-hallucination gating, and the 20-question smoke test. → [full brief](../roadmap/07-portfolio-projects.md#2--ai-personalisation-demo)

### 3 · AEO/GEO Audit
**onvoyage-ai/gtm-engineer-skills** — proves the GEO-as-eval-loop discipline: an executable audit + fix, published as a diff. → [full brief](../roadmap/07-portfolio-projects.md#3--aeogeo-audit)

### 4 · Reverse-ETL Lead Routing
**Snowflake + dbt + Hightouch → HubSpot** — proves warehouse scoring, gated (not additive) scoring, and idempotent write-back. → [full brief](../roadmap/07-portfolio-projects.md#4--reverse-etl-lead-routing)

### 5 · n8n Inbound-to-CRM Flow
**n8n** — proves the integration spine end-to-end: verify → dedup → idempotent upsert → dead-letter. → [full brief](../roadmap/07-portfolio-projects.md#5--n8n-inbound-to-crm-flow)

### 6 · Claygent Research Agent
**Clay + Anthropic/OpenAI** — proves AI-column gating, refusal handling, and provenance-over-raw-value. → [full brief](../roadmap/07-portfolio-projects.md#6--claygent-research-agent)

## Built for a real hiring need (Nov 2026)

Two briefs aimed at problems named in live job postings, each with a results table (metric, how to measure it, honest baseline). *Last checked: 17 Nov 2026.*

### 7 · Inbound Routing and SDR Handoff Loop
**Webhook + Clay + Salesforce/HubSpot + Slack** · built for the handoff and feedback-loop work in Clay's GTM Engineer, Marketing posting. Proves routing, follow-up SLAs, an exception queue and a feedback loop that changes the rules. → [full brief](../roadmap/07-portfolio-projects.md#7--inbound-routing-and-sdr-handoff-loop)

### 8 · GTM Agent Reliability Harness
**Durable workflow runner + sandbox + schema validation + CRM upsert** · built for the reliability bar in Baseten's GTM Engineer posting. Proves retries, idempotency, logs and recovery under four injected faults. → [full brief](../roadmap/07-portfolio-projects.md#8--gtm-agent-reliability-harness)

**Templates:** README, eval report and presentation templates live in [💻 landedjobs/ai-engineer-portfolio-projects/templates](https://github.com/landedjobs/ai-engineer-portfolio-projects/tree/main/templates) (MIT).

## How to present a GTM project

The build is half the signal; the *framing* is the other half.

1. **One public repo per project.** A dedicated repo reads as a finished artifact; a folder buried in a mono-repo does not.
2. **A case-study README.** Open with the number you moved (cost-per-lead drop, coverage lift, reply-rate delta), *then* the problem, *then* the stack and the architecture. Lead with revenue, not the pipeline diagram.
3. **A public writeup.** A short post on LinkedIn or your own blog per build — the case study in prose. This is what surfaces in search and gets the repo seen.
4. **Synthetic data by default.** Use customer-shaped synthetic data in the public repo; never commit real PII or a customer export.
5. **Name the failure modes.** A `## What would break in production` section (rate limits, 4xx retry loops, refusals, unverified emails) signals you grade reliability, not the happy path — the take-home rubric's real bar.

> Test yourself on the concepts behind these projects with the [86-question skills check](../skills-check.md).


<!-- landed-apply-cta -->
<table><tr><td>
<b>⚡ <a href="https://app.landed.jobs/signup?from=github&amp;cta=github-guide-apply&amp;item=become-a-gtm-engineer&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=github-become-a-gtm-engineer&amp;utm_content=guide-apply-file">Auto-apply to GTM engineer jobs that match you →</a></b><br>
Upload your resume once. <a href="https://www.landed.jobs">landed</a> finds the roles that fit you and applies within hours of them going live, so you actually hear back.
</td></tr></table>

---

<sub>Part of [Become a GTM Engineer](../README.md) · Maintained by [Landed](https://landed.jobs) · MIT-licensed.</sub>
