---
tags: [project, next]
---

# Next steps

## The chain that unlocks Mundra data

These must happen in order. Each one is blocked by the one above it.

1. **Parse the borelog plates properly.** They currently fall back to PyMuPDF with no table layout. This is the first link.
2. **Then borehole sample rows exist.**
3. **Then the shear reader can attach** its 16 correctly-read sheets.
4. **Then the laboratory reader** can be extended for the Mundra columns, which it currently refuses: no energy-corrected N value, no silt factor, no swelling pressure.

## Independent of that chain

- **Fix the invented table labels.** The answer makes up what IS 1893 Table 2 and Table 4 contain. Values and pages are correct; the wording is not. Root cause is a design error: the rule sits in the SQL prompt, which the answer model never reads. See [[Open gaps]].
- **Two-scope design.** One boundary for text and chunks, a second and deeper one for data extraction. Today there is one boundary for every stage.
- **Verify three guardrails against the source.** The SELECT-only check, the row limit and the statement timeout are believed present but were never read back from `sql_tool.py`. Safe regardless, because the login is read-only. See [[Guardrails]].
- **Complete the data dictionary column list** from `schema.sql` and the 24 migrations. See [[Data model]].
- **Build observability.** Nothing is measured. Blocks any price quote. See [[Observability plan]].

## Before any cloud move

Five portability items, about three days of work. See [[Cloud - AWS vs GCP]].

Related: [[Status]], [[Open gaps]]
