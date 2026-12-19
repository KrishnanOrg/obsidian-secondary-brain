---
tags: [resource, observability]
status: not built
---

# Observability plan

**Nothing is built.** Token consumption has never been measured, which is why no running cost has been quoted to the client.

## Framework

**Langfuse, self-hosted.** Open source, integrates with LangChain, already named in the architecture brief. LangSmith does the same job but is paid and keeps traces on its own servers; for client report data the traces must stay inside an account CENGRS controls.

Langfuse keeps traces in **its own database**, separate from `cengrs-db`. A log store that grows every second does not share a database with the tables that answer questions.

## Stages traced

**Ingestion, one trace per report, one span per stage.** Register, page scope, classify, parse, redaction check, page attribution check, metadata, chunk, embed, and one span per reader. Model calls at stages 3, 7 and 10.

**Questions, one trace each.** Question received, router, SQL written, SQL run, search, merge, answer, citation check, user feedback. Model calls at stages 2, 3 and 7.

## Metrics

| Per report | Per question |
| --- | --- |
| Time per stage and total | Total and per-stage time |
| Pages read, pages skipped by scope | Tokens and cost |
| Tokens and cost on model steps | Route the router picked |
| Rows written by each reader | SQL ran or errored |
| Refusals and issues by rule | Chunks returned, and from which reports |
| Failures and retries | Refusals, where it said the reports do not say |
| | Thumbs up or down |

## Watch daily

| Metric | Why |
| --- | --- |
| **Cost per question** | The number needed to quote a pilot price |
| **Cost per ingested report** | Multiplied by 4,000, the one-time ingestion bill |
| **SQL error rate** | Generated SQL drifts without a code change. Catches it before a user does |
| Refusal rate by rule | Says which reader to build next |
| Per-stage response time | One question has taken 10.7, 29 and 525 seconds; which stage was slow is currently unknowable |
| Answers covered by citation | The one failure a client will not forgive |

## Volume and retention

At 4,000 to 5,000 questions a month: about 45,000 question spans a month, plus roughly 64,000 spans once during bulk ingestion of 4,000 reports. Small for Langfuse on a single managed Postgres instance.

- Full trace detail, including prompts, generated SQL and retrieved chunks: **90 days**
- Daily totals: **kept indefinitely**
- **Report page text never enters a trace.** Page numbers and row counts only. Traces are a different security surface from the database

## First three steps

1. Bring the Langfuse container back up and confirm it connects
2. Wrap every model call. These are the only stages that cost money
3. Add span timing to the stages that make no model call. Cheap, and it is what turns a 525-second question into a diagnosable one

Related: [[Evaluation]], [[Cloud - AWS vs GCP]], [[Open gaps]]
