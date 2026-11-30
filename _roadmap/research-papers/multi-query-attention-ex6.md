---
title: "Exercise 6: Derive batched MHA cost"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 15
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Section 2.3.1 [P]

**Symbols.** b = sequences in a batch; n = query positions or generated steps; m = cached/key positions; d = model width; h = query heads; k = key/query width; v = value width. O describes an asymptotic upper growth bound; Theta describes a matching growth rate. These are not exact byte or latency measurements.

- **a.** Count operations separately for Q/K/V projections, query-key scores, weighted values, and the output projection. Count a multiply-add as two arithmetic operations.
- **b.** Derive a general expression, then apply m=n, k=v=d/h, and n<=d. Can you recover the paper's arithmetic bound and memory-size bound?
- **c.** Divide memory access by arithmetic work. Which terms are simplified using the assumptions? What changes when n>d or score matrices are not materialized?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
