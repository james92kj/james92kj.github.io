---
title: "Exercise 17: Measure Table 2 rather than infer its timings"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 26
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** All four timing rows, including local variants and beam decoding [P]

- **a.** Plan measurements for training, encoding, greedy decoding, and beam decoding. Which entries lack raw timings in the prose and therefore require new measurements?
- **b.** Record the original timing hardware separately from training hardware. Match the fixed padded cache, batch, sequence lengths, decoding settings, and compilation conditions; then design a separate growing-cache test.
- **c.** Specify repeats, synchronization, summary statistics, and uncertainty. How will you label a GPU result that tests the same hypothesis but uses different hardware?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
