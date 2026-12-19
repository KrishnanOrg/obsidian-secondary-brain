---
tags: [project, decisions]
---

# Decisions

Rulings made during the build, with the reason. A decision recorded badly gets re-argued six weeks later.

## Ingest once, from the original PDF

Reports are ingested from the client's original file, never from a trimmed copy, and the system reads only the pages in scope for the current phase. The alternative, trimming each PDF first, was rejected: it adds a manual step before every ingestion and loses the ability to widen scope later.

A 573-page original was registered at scope 1 to 37 and compared page by page against the previously trimmed version. Identical: page types, seven metadata fields, 77 chunks, text, four seismic rows. The trimmed document was then deleted.

## Abandon re-parsing to recover two labels

Re-parsing pages 151 to 175 of the sample report would have recovered two labels. It moved a sentence printed on page 167 onto page 166. Abandoned, old text restored.

The cause was not random instability. The input had changed: a fixed detector left a line on page 166, and the page-167 sentence merged onto it. A wrong citation is worse than two recovered labels, and the value in question was already stored elsewhere.

## Hide new columns from the SQL generator by default

See [[Lessons learned]] for the measurement. The rule: a column that records how the system processed a document does not belong on `documents` at all. If it must go there, it goes in `HIDDEN_COLUMNS`.

## Tables by kind of data, not by template

A new template gets a new reader, which writes into the tables that already exist. No duplication, and one question finds data from every template at once. See [[Readers and tables]].

## Refuse, and record the refusal

A reader that cannot understand a table refuses it and writes a row to `extraction_issues`. It never guesses.

Step 78 made this complete: an audit found four readers refusing silently or crashing. Seven named rules were added. The principle: *a refusal is a decision, and a decision nobody can see afterwards is no better than a silent failure.*

## Two agents, not five

See [[Engineering standards]].

## Langfuse, self-hosted, not LangSmith

LangSmith is paid and keeps traces on its own servers. For client report data the traces must stay inside an account CENGRS controls. See [[Observability plan]].

Related: [[Lessons learned]], [[Open gaps]]
