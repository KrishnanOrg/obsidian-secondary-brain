---
tags: [project, gaps]
---

# Open gaps

Ordered by what blocks what.

## Blocks client acceptance

| # | Gap | Detail |
| --- | --- | --- |
| 1 | Invented table labels | The answer makes up what IS 1893 Table 2 and Table 4 contain. Values and pages correct, wording generated. Design error: the rule sits in the SQL prompt, which the answer model never reads. No faithfulness check would catch this class of error |
| 2 | One sweep question passes from the wrong report | Retrieves evidence from a different report than intended |
| 3 | One sweep question still fails | Its evidence chunk ranks tenth either way |
| 4 | Comparison detection is narrow | Needs a place word and a judgement word. Catches 2 of 47 questions. "Differ", "both", "each report" do not trigger it |

## Blocks Phase 2 and scale

| # | Gap | Detail |
| --- | --- | --- |
| 5 | Borelog plates not parsed | PyMuPDF fallback, no table layout. First link in the chain in [[Next steps]] |
| 6 | Laboratory reader rejects Mundra columns | No energy-corrected N, no silt factor, no swelling pressure |
| 7 | One scope boundary for every stage | Needs two: text to the front boundary, data deeper |
| 8 | Query path does not read the page scope | Matched only by ingestion discipline, not enforcement |
| 9 | Two-stage retrieval needed | Current retrieval ranks across everything |
| 10 | GEF files unused | The largest unexploited asset in the client's own material. See [[Report corpus]] |
| 11 | Token consumption not tracked | Blocks any cost quote |

## Housekeeping

| # | Gap | Detail |
| --- | --- | --- |
| 12 | Three guardrails unverified against source | SELECT-only check, row limit, statement timeout |
| 13 | Four CPT calculation pages never read | Pages 165, 166, 167, 254, recorded as `cpt_calc_page_no_values` |
| 14 | Twenty orphan chunks | Pages 15 to 30 of Volume-7A, from a run stopped by memory exhaustion |
| 15 | GT-1772 metadata conflict | Still unresolved after the report-number rule |
| 16 | Reranker built but off | 19 to 24 seconds for 20 candidates on CPU |
| 17 | Development machine memory | 16 GB. Chunking and full evaluation runs stopped by the OS roughly seven times |

## Found in the client's own documents

Not our defects, but worth telling the client.

1. Volume-7A page 94 prints the total depth of sounding eCPT-417 as 12.76 m; the summary table on page 7 gives 13.04 m.
2. The project folder is named `222011N`, while every page inside prints `222011D`.

Related: [[Next steps]], [[Status]]
