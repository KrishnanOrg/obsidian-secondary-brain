---
tags: [archive, client, feedback]
date: 2026-11
---

# Demo feedback — first CENGRS report

The first demonstration to [[CENGRS Geotechnica]] was accepted with corrections. This note is archived because the work it describes is done, but it explains why the seismic and CPT calculation tables exist.

## What Dr. Abhishek raised

| # | Area | Outcome |
| --- | --- | --- |
| 1 | Relative density | Answered |
| 2 | Cone details, page 81 | **Failed at the demo.** A CPT reader now stores cone type and sounding details |
| 3 | Tabular results, page 85 | **Failed at the demo.** Addressed by the CPT layer and calculation readers |
| 4 | Site class and seismic zone | Answered from stored rows. Values and pages correct; the description of what a standard's table contains is still generated. See [[Open gaps]] |
| 5 | Liquefaction | Answered |
| 6 | Raft settlement and bearing capacity | Answered from stored rows |

## What the fixes produced

**Seismic.** `seismic_parameters` built. On the sample report, 10 rows; Clinker, 4 rows, Zone V; GT-1772, 1 row, zone II; 1449-R2, 0. The question answers 10 of 10 on both reports.

Two changes were needed beyond the original brief: a router rule had been sending every question containing "seismic" to search only, and one sentence was needed in the SQL prompt so reports without structured data return no query instead of an empty one.

**CPT calculations.** `cpt_foundation_calcs` built. 74 rows on the sample report: four bearing capacities (1329.28, 2197.97, 1410.59, 2263.57 kPa), three settlement input sets (440, 310, 330 kPa) and three settlement totals (2.09, 4.93, 4.97 cm).

Two columns made this work: `unit_source`, and `report_created_as_printed` — the footer timestamp, which ties an input page to its results page. Results pages that print no calculation type inherit it from their evidence pages, either by a shared heading set or by a shared footer timestamp.

## Also agreed at that meeting

- Digital reports first. The scanned archive is deferred.
- Phase 1 ends at VARIABILITY IN SURFACE CONDITION, roughly the first 30 pages.
- Elamurugan asked for graded easy, medium and hard question sets. Still not built.

Related: [[Phases]], [[Readers and tables]], [[Status]]
