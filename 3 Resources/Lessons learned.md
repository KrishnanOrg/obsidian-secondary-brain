---
tags: [resource, lessons]
---

# Lessons learned

Findings that cost real time to discover. Each one is measured, not a hunch.

## One new column can break an unrelated question

Four new columns on `documents` took check C9 from **10 of 10 to 0 of 10**. The generator stopped selecting `water_table_m_handwritten` from `boreholes`, a table the new columns never touch.

Confirmed by alternating hidden and visible in one process, ruling out drift. The permanent fix became `HIDDEN_COLUMNS`. See [[Data model]].

## Explaining more in a prompt makes the generator reach further

Adding explanatory text to the SQL prompt broadens what it reaches for in **unrelated** questions. Measured four times.

The clearest case: a paragraph explaining recommended versus CPT-computed bearing capacity made a factor-of-safety question query `recommendations`, get 33 rows, skip the fallback and report no factor of safety. It had passed 5 of 5 before and failed 5 of 5 after. Reverted.

## But a new table needs no prompt rules at all

When `cpt_foundation_calcs` was added, three staged attempts were planned. **Stage A was enough: the schema alone.** No prompt change, no evidence change. The generator found the table and queried it correctly. The question went to 10 of 10, and three other checks were unchanged.

## Change what the model sees, not what it is told

Evidence-side fixes work where prompt rules fail. The clearest failure of the other approach: the rule about not describing a standard's tables was written into the SQL prompt, which the **answer** model never reads. The answer still invents those descriptions today.

## At ingest time we can look at every page; at query time we can only rank

A fact whose heading wording varies cannot be found reliably by search. The same seismic fact ranked 1st and 2nd in one report and 25th and 22nd in another, purely because of heading wording. It is now extracted at ingestion.

## The model calculates whatever the query does not hand it

Partial aggregates move the error rather than removing it.

## A plausible survey excerpt is not evidence

A brief claimed the CPeT-IT settlement results existed only as curves. False — pages 248, 250 and 255 print "Total calculated settlement" as numbers, and two more pages hold bearing tables. The claim was built from an 800-character excerpt. Acting on it would have made the system **deny a number the report prints**.

Rule adopted: expected values in a check list are marked "reported, verify against the page" unless the page has actually been read.

## The obvious safety test can be the leaky one

Testing each redacted span's own darkness looks like the careful fix. On page 7 of the sample report a span only **31% dark** holds the redacted site name. That test would have leaked it. See [[Guardrails]].

## Two steps were spent on the wrong thing

Steps 62 and 63 perfected one answer while the bigger question — whether the approach generalises to another client project — went untested. Rule adopted: *before any correctness fix, does this block the client? If not, it waits until the approach is proven to generalise.*

Related: [[Decisions]], [[Engineering standards]]
