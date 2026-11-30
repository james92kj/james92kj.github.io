---
title: "Exercise 3: Calculate two heads by hand"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 12
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Attention equations; exercise inputs are illustrative

Use unscaled scores: q1=(ln 4, 0), q2=(0, ln 4); k1=(1,0), k2=(0,1); v1=(2,0), v2=(0,4). Softmax converts scores s_i to exp(s_i)/sum_j exp(s_j).

- **a.** Calculate the query-key scores, attention weights, and weighted-value output for each head.
- **b.** Construct a case where different queries produce the same output. What does that tell you about the word 'can' in our explanation?
- **c.** Repeat with an explicit 1/sqrt(2) score scaling. How do the weights change?

## Material

- [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
