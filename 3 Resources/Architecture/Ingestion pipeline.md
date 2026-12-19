---
tags: [resource, ingestion]
---

# Ingestion pipeline

Ten stages, once per report. Each writes to the database before the next begins, in per-page transactions, so an interrupted run leaves nothing half-written.

| # | Stage | Model call | Writes |
| --- | --- | --- | --- |
| 1 | **Register** the PDF, create page rows, render page images for pages in scope | no | `pages` |
| 2 | **Page scope** — find the phase boundary for this document | no | `document_scope` |
| 3 | **Classify** each page: narrative, data table, graph, other. Graph pages get no caption | yes | `pages.page_type` |
| 4 | **Parse** with Docling, PyMuPDF fallback | no | `pages.raw_text` |
| 5 | **Redaction check** — remove redacted content before storage | no | `redaction_removed` |
| 6 | **Page attribution check** — confirm no text filed under the wrong page | no | flags only |
| 7 | **Metadata** — report number, project number, client, site, date, type | yes | `documents` |
| 8 | **Chunk** the in-scope text | no | `chunks` |
| 9 | **Embed** with bge-m3, 1024 dimensions, locally | yes | `chunks` |
| 10 | **Readers** — seven in turn | yes | their tables, or `extraction_issues` |

## Scope behaviour

Widening scope later and re-running deletes nothing. **Narrowing** deletes text and chunks beyond the new boundary, because each reader rewrites all its own rows. This holds for text and chunks only.

## Measured on Volume-7A

98 page rows, 12 page images, 69 pages parsed in 1,006 seconds with 15 PyMuPDF fallbacks, 0 redaction removals, 5 narrative / 4 data table / 3 other.

Related: [[Phases]], [[Readers and tables]], [[Guardrails]]
