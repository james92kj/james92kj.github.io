---
title: "The attention sink at the start of each cached chunk"
subject: kv-cache
stage: "Today's model designs"
order: 4
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** How much of the error from joining cached chunks is fixed by recomputing only the first few tokens of each chunk?

**Why it matters.** A fixed rule is much simpler to serve than choosing tokens at run time.

**What the paper showed.** The paper says the main error sits in a fixed place: the first tokens of each chunk. A fixed rule could then replace the search for tokens at run time.

**What is new here.** A direct comparison with the token choice from the step before, at the same cost.

**Needs.** 1 GPU.

**Needs first.** RAG chunks in any order: which tokens must be recomputed?

## Material

- [EPIC: Efficient Position-Independent Caching for Serving Large Language Models](https://arxiv.org/abs/2410.15332) (arXiv 2410.15332)

## Attempts

None yet.

## Final solution

Not written yet.
