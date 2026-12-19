---
tags: [resource, extraction]
---

# Readers and tables

Seven template readers. Three of them share one table.

| Reader | Writes to |
| --- | --- |
| `extract_cengrs_borelog` | `boreholes`, `samples` |
| `extract_cengrs_lab` | `samples` |
| `extract_cengrs_shear` | `samples` |
| `extract_cengrs_bearing` | `recommendations` |
| `extract_cengrs_cpt` | `cpt_soundings`, `cpt_layers` |
| `extract_cengrs_cpt_calcs` | `cpt_foundation_calcs` |
| `extract_cengrs_seismic` | `seismic_parameters` |
| **every reader** | `extraction_issues` |

Plus two generic readers from the earlier corpus: `extract` and `extract_handwritten`.

## Why three readers in one table is not duplication

Each owns its own columns.

| Reader | Columns it writes to `samples` |
| --- | --- |
| Borelog | Identity: borehole, depth, sample number. SPT blow counts. Soil class |
| Laboratory | Grain size, Atterberg limits, density, moisture |
| Shear | Cohesion, friction angle, test type |

A **guard** protects that sharing. If the borelog reader runs again and finds another reader's values on those rows, it stops and reports rather than deleting them. With `--force` it preserves those values and rewrites them onto the new rows. One reader cannot erase another's work.

## Where each reader gets its text

Five of the seven open the PDF directly. Two, **borelog and bearing**, read `pages.raw_text` instead. This matters when re-parsing is considered: a change to the stored text changes what those two see.

## When was each built

| Phase | Readers added | Tables added |
| --- | --- | --- |
| Base system, before CENGRS | `extract`, `extract_handwritten` | `documents`, `pages`, `chunks`, `boreholes`, `samples`, `recommendations`, `pile_capacities`, `extraction_issues` |
| First CENGRS report, the demo build | borelog, lab, shear, bearing, cpt | `cpt_soundings`, `cpt_layers` |
| After the demo feedback | cpt_calcs, seismic | `cpt_foundation_calcs`, `seismic_parameters` |
| Mundra | **none** | `document_scope` only, plus columns on `documents` |

That last row is the proof that the approach generalises: two new projects, no new reader, no new data table.

Related: [[Data model]], [[Status]], [[Guardrails]]
