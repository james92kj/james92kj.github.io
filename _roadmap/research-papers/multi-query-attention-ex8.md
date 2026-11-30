---
title: "Exercise 8: Derive incremental MQA cost"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 17
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Section 3.1 [P]

**Symbols.** b = sequences in a batch; n = query positions or generated steps; m = cached/key positions; d = model width; h = query heads; k = key/query width; v = value width. O describes an asymptotic upper growth bound; Theta describes a matching growth rate. These are not exact byte or latency measurements.

- **a.** Repeat the preceding derivation for MQA. Which memory term changes with the number of heads, and which terms remain?
- **b.** Identify the contributions from activations, K/V, and projection weights. Explain the role of batch size in the resulting ratio.
- **c.** State the reuse assumptions needed for the shared cache to reduce traffic. Does reducing one traffic term by a factor guarantee the same reduction in total runtime?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
