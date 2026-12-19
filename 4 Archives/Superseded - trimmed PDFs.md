---
tags: [archive, superseded]
---

# Superseded — trimmed PDFs

For a while the Mundra reports were going to be trimmed before ingestion. Rajaganesh built a small app that cut each report down to its front section, because the full volumes are long and the worry was that OCR cost across 4,000 reports would be unaffordable.

**This approach was dropped.** Reports are now ingested once from the client's original PDF, and the system reads only the pages in scope. See [[Decisions]].

Why it was dropped:

- Trimming adds a manual step before every ingestion, 4,000 times
- It loses the ability to widen scope later without starting again
- The cost worry was misplaced for digital reports: they are text-based and need no OCR

The original 573-page Clinker PDF was registered at scope 1 to 37 and compared page by page against the trimmed version. Identical: page types, seven metadata fields, 77 chunks, text, four seismic rows. The trimmed document was then deleted.

Kept here because the question will come back when someone looks at the page count of a 17-volume project.
