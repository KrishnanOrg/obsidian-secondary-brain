---
tags: [area, process]
---

# Engineering standards

How [[THE APEX]] works on [[CENGRS RAG]]. These rules were learned the hard way; each one cost time before it was written down.

## Working rules

1. **Permanent fixes, never patches.** A workaround that moves the error is not a fix.
2. **Before any correctness fix, ask whether it blocks the client.** If not, it waits until the approach is proven to generalise. Two steps were spent perfecting one answer while the bigger question went untested.
3. **Change what the model sees, not what it is told.** Evidence-side fixes work where prompt rules fail. Measured four times.
4. **Expected values in a check list are marked "reported, verify against the page" unless the page has been read.** Several briefs asserted things the report contradicted.
5. **A refusal is a decision.** A decision nobody can see afterwards is no better than a silent failure.
6. **Dry run before writing.** A dry run caught a rule that would have promoted a university's name to a report number.
7. **When a check drops, re-measure the baseline with the change stashed before blaming the change.**

## Agents

Two now, three later. Deliberately smaller than the five first proposed: with one builder, one machine and one step at a time, five agents spend their time staying in sync.

| Agent | Job | When |
| --- | --- | --- |
| **Builder** | Writes code changes from a written brief. Reports a problem before fixing it | Now |
| **Evaluator** | Runs the sweeps and the ten-run checks against a same-day baseline, decides pass or fail. Cannot edit code | Now |
| Reader builder | One new template at a time | When templates arrive in bulk |
| DevOps, including database scaling | Docker, Terraform, secrets, cloud, indexes, backups | When the cloud move begins |
| Orchestrator | Splits work, collects results. No merge rights | When three or more run at once |

**No dedicated database architect.** Schema changes here are rare and small. The real database risk is not design, it is that one new column quietly breaks an unrelated question, and that is caught by the evaluator. A database specialist earns its place at scale, folded into DevOps.

**No query-writing agent.** The SQL generator writes queries at question time, as part of the product. What it needs is testing, not another agent.

**Krishnan orchestrates.** Deciding the next step, writing the brief and checking the result is the most important job in the project and is not handed to an agent at this size. Even once an orchestrator exists, only the evaluator's pass and a human yes merge anything.

## Code structure

Partly layered, not fully. Ingestion, query, evaluation and the app are separate: `src/ingest/`, `src/query/`, `eval/`, Streamlit. Inside those, files do more than one job, and the guardrails live inside the files they protect rather than in a layer of their own. Acceptable for a proof of concept; worth tidying before several people work in parallel.

Related: [[Decisions]], [[Lessons learned]], [[Evaluation]]
