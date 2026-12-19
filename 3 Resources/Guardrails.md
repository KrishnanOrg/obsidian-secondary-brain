---
tags: [resource, guardrails, security]
---

# Guardrails

Five layers. "Verified" means tested or measured during the build.

## Database layer

| Guard | Prevents | Verified |
| --- | --- | --- |
| Read-only login `rag_reader` | Any write. No insert, update, delete or drop permission exists, whatever a prompt asks for | Yes, by the grant |
| `HIDDEN_COLUMNS` | A new column silently breaking an unrelated question | Yes, measured: 10/10 to 0/10 and back |
| `document_scope` not granted to `rag_reader` | Control data entering the SQL prompt | Yes |

## SQL layer

| Guard | Prevents | Verified |
| --- | --- | --- |
| `NO_QUERY` rule | Writing SQL against a report with no structured data instead of searching it | Yes |
| `has_structured_data` set only when rows are written | Querying tables that are empty for that document | Yes |
| SELECT-only check before execution | A non-read statement reaching the database | **No.** Believed present, never read back from `sql_tool.py`. Read-only login makes it safe regardless |
| Row limit and statement timeout | A runaway query | **No.** Same caveat |

## Answer layer

| Guard | Prevents | Verified |
| --- | --- | --- |
| As-printed values only | Quoting a computed number as though the report printed it | Yes, by schema design |
| Page citation on every value | A number with no evidence | Yes: 264 pages, 482 chunks, zero misattributions |
| Says so when the reports do not say | Inventing a plausible value | Yes: a steel grade question correctly returns that none is stated |
| No judgement between sites | The system making an engineering decision | Yes, tested |

## Data layer

| Guard | Prevents | Verified |
| --- | --- | --- |
| Read by label, never by position | A shifted column producing a wrong value | Yes, by design |
| Refuse and record | Silent failure, and crashes | Yes. Seven named rules added in step 78 |
| Redaction removed before storage | Redacted content reaching the database | Yes, measured |
| Page attribution check after every text write | Text filed under the wrong page | Yes, standing. Costs 0.056 s a page, about 1% of parsing |

## Change layer

| Guard | Prevents | Verified |
| --- | --- | --- |
| Both sweeps must pass before a change is kept | A fix breaking something elsewhere | Yes, as practice. Not automated |
| A dropped check triggers a baseline re-measurement first | Chasing a regression that was never there | Yes, standing rule |

## The redaction trap

The original detector treated a dark drawing's bounding rectangle as a solid block, so a table's four-line border hid every value inside it. It removed 708 real spans on one report, and 440, 360, 921 and 120 on others — including a complete selected design profile and a run of consolidation tables.

The obvious fix, testing each span's own darkness, would have been **worse**. On page 7 of the sample report a span that is only 31% dark holds the redacted site name. A per-span darkness test would have leaked it.

The fix judges the area actually painted, and computes annotation coverage exactly rather than on a grid, because the thinnest genuine margin measured was 0.5008. Result: 238 of 241 real removals survive; the 3 lost were exactly the false positives.

Related: [[Evaluation]], [[Lessons learned]], [[Open gaps]]
