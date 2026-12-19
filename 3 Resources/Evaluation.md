---
tags: [resource, evaluation]
---

# Evaluation

Two fixed sweeps are the gate every change passes before it is kept.

| Sweep | File | Questions | Baseline |
| --- | --- | --- | --- |
| Original | `eval/sweep.py` | 22 | 21 of 22 |
| CENGRS | `eval/sweep_cengrs.py` | 23 | 22 of 23 |
| Both | `eval/all.py` | 45 | Run before any commit |

The original sweep searches all reports unfiltered, so **adding a document changes its result**.

## Method

- A question whose result varies between runs is run **ten times** and the pass rate recorded. Several defects were only visible this way: one question passed 5 of 5 before a prompt change and failed 5 of 5 after it.
- Runs use `--runs 1` in the foreground, because the 16 GB development machine repeatedly stopped longer runs.
- **Standing rule: when a check drops, re-measure the baseline with the change stashed, before blaming the change.**

## What the sweeps do not catch

There is **no faithfulness check**. Nothing detects an answer that quotes the right value from the right page but invents the description around it. That is open gap 1. See [[Open gaps]].

## Proposed, not built

Elamurugan proposed mean reciprocal rank for retrieval, and faithfulness, relevance and correctness scoring for answers. Graded easy, medium and hard question sets are also proposed.

## How this differs from observability

Evaluation runs fixed questions with known answers **before** a change goes in: *did we break anything?* Observability records what real users do **afterwards**: *how is it behaving?*

They feed each other. Langfuse can store evaluation scores over time, and a real question answered badly becomes a new evaluation question, so the test set grows from real use.

Related: [[Observability plan]], [[Engineering standards]]
