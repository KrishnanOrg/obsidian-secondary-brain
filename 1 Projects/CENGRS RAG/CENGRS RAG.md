---
tags: [project, cengrs, moc]
status: active
client: CENGRS Geotechnica Pvt. Ltd.
started: 2026-10
---

# CENGRS RAG

Ask-my-geotechnical-reports system for [[CENGRS Geotechnica]]. A person asks a question in plain language; the system answers from the client's own PDF reports and cites the page every value came from.

Built by [[THE APEX]].

## Where things stand

See [[Status]]. In one line: Phase 1 works on the first sample report and on two Mundra documents; the back-of-volume plate data is not yet readable.

## The project

- [[Status]] — what is done, what is running, what is blocked
- [[Phases]] — Phase 1 to Phase 4, as the client defined them
- [[Next steps]] — the ordered list of what to do next
- [[Decisions]] — rulings made, and why
- [[Open gaps]] — every known defect and missing piece

## The system

- [[System architecture]] — the four parts and how they connect
- [[Tech stack]] — every library and model, and what is deliberately not used
- [[Data model]] — the data dictionary
- [[Readers and tables]] — which reader writes which table
- [[Ingestion pipeline]] — the ten stages
- [[Query path]] — router, SQL, hybrid search, answer
- [[Guardrails]] — what stops a wrong answer
- [[Evaluation]] — the sweeps and the baselines
- [[Observability plan]] — logging, not yet built
- [[Cloud - AWS vs GCP]] — portability and the service mapping

## Context

- [[Report corpus]] — what the client has, and what is ingested
- [[People]] — who is who
- [[Lessons learned]] — findings that cost time to discover
- [[Glossary]] — geotechnical and system terms

## Formal documents

Two versioned documents are kept outside this vault, as Claude docs, and are updated whenever the code changes.

- Business Requirements Document — requirements grouped into eight capabilities
- Technical Design Document — the full technical record

This vault is the working brain. Those two are what the client and the team read.
