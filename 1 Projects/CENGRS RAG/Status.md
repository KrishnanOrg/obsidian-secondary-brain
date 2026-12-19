---
tags: [project, status]
updated: 2026-12-19
---

# Status

Phase 1 works on three documents. The data behind the plates at the back of each volume is not reachable yet, and that is the next real piece of work.

## Documents ingested

| Document | Project | Pages in scope | State |
| --- | --- | --- | --- |
| Sample report 225092D-R2 | First CENGRS report | Full | Working. All demo questions answered |
| Clinker report 224133N | Mundra | 1 to 37 of 573 | Working. Front section answers questions |
| Volume-7A | Mundra 222011D | 12 to 98 | Text side works. No extracted rows |
| 1449-R2 | Earlier corpus | Full | Working |
| GT-1772 | Earlier corpus | Full | Working. One unresolved metadata conflict |

## Evaluation baselines

- Original sweep: **21 of 22**
- CENGRS sweep: **22 of 23**

The original sweep searches all reports unfiltered, so adding a document changes its result. A drop there is not automatically a regression. See [[Evaluation]].

## What Volume-7A proved

Six readers met a project none of them were built for. Not one wrote a wrong value.

- Seismic, CPT, bearing, borelog: 0 rows, correctly
- CPT calculations: 4 candidate pages, 0 rows, 4 issues recorded
- Laboratory: 14 pages refused, each naming the three columns it could not find
- Shear: all 16 sheets read correctly, all refused because no borehole sample rows existed to attach them to

That last line is the whole blockage in one sentence. See [[Next steps]].

## Last completed work

Step 80: comparison-only interleaving in retrieval. Took the original sweep from 17 of 22 to 21 of 22. Committed and pushed.

Related: [[Open gaps]], [[Phases]]
