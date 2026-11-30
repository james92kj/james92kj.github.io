---
title: "Exercise 12: Calculate perplexity from probabilities"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 21
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Quality-metric practice; connects Tables 1 and 3

For correct-token probabilities p_i, use H=-(1/N) sum_i ln(p_i) and perplexity=exp(H). H is mean negative log-probability; N is the number of scored units.

- **a.** Given p=[0.5, 0.25, 0.125, 0.5], calculate total negative log-probability, H, and perplexity. Which quantities change if the sequence is duplicated?
- **b.** Explain how padding, sentence boundaries, and excluded prompt tokens affect the denominator. How do you combine results from unequal-length examples?
- **c.** How do per-word and per-subword perplexity differ? When is comparing perplexities across tokenizers misleading?

## Material

- [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
