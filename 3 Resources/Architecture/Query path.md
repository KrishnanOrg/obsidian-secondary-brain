---
tags: [resource, retrieval]
---

# Query path

A question takes one of two routes, or both. The SQL route is what distinguishes this from a plain document search.

| # | Stage | Model call |
| --- | --- | --- |
| 1 | **Router** picks the route. Rule-based, with a model call as fallback | fallback only |
| 2 | **SQL tool** writes a query against the extracted tables, using a schema description built live from `information_schema` minus the hidden columns. Runs through the read-only login | yes |
| 3 | **Hybrid search** — pgvector cosine for the vector half, PostgreSQL full-text with BM25 and OR matching for the keyword half | embedding |
| 4 | **Merge** by reciprocal rank fusion | no |
| 5 | **Answer** written from the retrieved evidence, quoting as-printed values | yes |
| 6 | **Citation** — each value carries its `source_page` | no |

## Why facts are extracted at ingestion rather than searched for

**At ingest time we can look at every page; at query time we can only rank.**

A fact whose heading wording varies between reports cannot be found reliably by search. On the sample report a seismic heading repeated the question's words and ranked first by vector and second by keyword. The same fact in another report, worded differently, ranked 25th and 22nd. That fact is now extracted at ingestion instead.

## Cross-report retrieval

| Kind | Detection | Retrieval |
| --- | --- | --- |
| Comparison | Needs **both** a place word and a judgement word. Catches 2 of 47 test questions | Slots shared round robin, so no report crowds out another |
| Everything else | The default | Merged by raw similarity score pooled across reports; the score floor applies to the pooled list |

Per-report fusion scores are rank-based, so pooling them would recreate the round robin the change was meant to remove. This distinction took the original sweep from 17 of 22 to 21 of 22.

## Two findings about prompts

**Adding explanatory text to the SQL prompt broadens what the generator reaches for in unrelated questions.** Measured four times. In one case a paragraph explaining recommended versus computed bearing capacity made a factor-of-safety question query the wrong table: 5 of 5 passing before, 5 of 5 failing after.

**A new table needs no prompt rules at all.** When the CPT calculations table was added, the schema alone was enough. The generator found it and queried it correctly with no prompt change and no evidence change.

Related: [[Data model]], [[Evaluation]], [[Lessons learned]]
