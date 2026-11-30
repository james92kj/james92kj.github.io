---
title: "Exercise 10: Audit and implement the attention code"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 19
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** All six pseudocode blocks [P]

- **a.** Check variable names, tensor ranks, and cache insertion/concatenation axes before implementing the pseudocode. Identify and repair inconsistencies.
- **b.** Implement a small PyTorch reference for all six operations. Verify that batched causal execution agrees with token-by-token cached execution.
- **c.** Tie MHA key/value projections across heads. Give MHA and MQA identical inputs, masks, Q/output projections, and matching shared K/V weights. Compare outputs. Why would independently chosen weights invalidate this check?
- **d.** Test empty and one-token caches, cache growth, and masking. Confirm that future tokens cannot affect earlier outputs.

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
