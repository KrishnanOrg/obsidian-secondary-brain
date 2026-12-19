---
tags: [resource, database]
---

# Data model

Tables are organised **by kind of data, not by report template**. A new template's reader writes into the tables that already exist, with the same columns and the same meaning, so one question finds data from every template in one place.

The authoritative definition is `scripts/schema.sql` plus migrations 001 to 024. The dictionary below is not a complete column list; it names the columns that came up during the build.

## Data dictionary

| Table | Purpose | Key columns known | Written by |
| --- | --- | --- | --- |
| `documents` | One row per document. Identity, client, site, date, revision | `report_no`, `client`, `site`, `date`, `report_type`, `has_structured_data`, `report_no_base`, `revision_as_printed`, `revision_source_page`, `superseded_by`, `project_no_as_printed` | Register, metadata reader |
| `document_scope` | Which pages are in scope. Control data, not report data. **Not granted** to the read-only login | Document, scope start, scope end | Scope tool |
| `pages` | One row per page: text and type | `raw_text`, `page_type`, `source_page` | Register, classify, parse |
| `chunks` | Text pieces with embeddings | Text, embedding (1024 dim), source page | Chunk and embed |
| `boreholes` | One row per borehole | `water_table_m_handwritten` | Borelog reader |
| `samples` | One row per sample. **Shared by three readers**, each owning its columns | Identity, SPT counts, laboratory values, cohesion and friction angle | Borelog, lab, shear |
| `recommendations` | Recommended design values stated in the report | Recommended bearing capacity | Bearing reader |
| `pile_capacities` | Pile capacity tables | Pile capacity values | Generic reader |
| `cpt_soundings` | One row per CPT sounding | Cone type, total depth | CPT reader |
| `cpt_layers` | Interpreted soil layers | Layer boundaries and properties | CPT reader |
| `cpt_foundation_calcs` | Bearing capacity and settlement computed by CPeT-IT and printed | `unit_source`, `report_created_as_printed`, `calc_type_as_printed` | CPT calculations reader |
| `seismic_parameters` | Zone, site class, standard table values | Zone, site class, table reference, value | Seismic reader |
| `extraction_issues` | **The shared log.** One row per refusal or flag, from every reader | Rule name, document, page, detail | Every reader |

## Two conventions that govern every table

**As printed, and converted.** Every value is stored twice: exactly as it appears with its printed unit, and converted. Only the as-printed value is ever quoted in an answer. A value the system computed never goes into a column named as-printed.

**`source_page`.** Every stored value carries the page it was printed on.

## Hidden columns

The SQL generator reads the live schema of `documents` from `information_schema`, so any column added there enters every SQL prompt.

In step 70, four new columns on `documents` took an unrelated check from 10 of 10 to 0 of 10. The generator stopped selecting `water_table_m_handwritten` from `boreholes`, a table the new columns do not touch. Confirmed by alternating hidden and visible in one process, which rules out drift.

The permanent fix is a `HIDDEN_COLUMNS` list. See [[Lessons learned]].

Related: [[Readers and tables]], [[Query path]], [[Guardrails]]
