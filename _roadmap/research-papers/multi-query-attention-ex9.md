---
title: "Exercise 9: Reconstruct the parameter-budget adjustments"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 18
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Architecture columns in Tables 1 and 3 [P]

A parameter is a learned model number. The feed-forward network is the per-token network following attention.

- **a.** Count attention-projection parameters for MHA, MQA, and every reduced-head or reduced-dimension alternative. Separately count the two feed-forward weight matrices.
- **b.** Using the correct number of attention and feed-forward modules, recover the feed-forward widths listed in Tables 1 and 3. State any assumptions about biases or layer counts.
- **c.** What does matching total parameters control? Design an additional comparison that keeps feed-forward width fixed. What extra information is needed to verify the complete model parameter totals?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
