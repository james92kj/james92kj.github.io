---
title: "Exercise 16: Reconstruct Table 2's arithmetic"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 25
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Section 4.3 and timing table [P]

Paper inputs: training-step times 433/425 ms for MHA/MQA; 32,768 input and 32,768 target tokens per step. Inference: 1,024 sequences, 128 input and 128 output tokens each. Encoder times 222/195 ms; decoder-step times 47/3.9 ms.

- **a.** Reconstruct the training, encoder, and decoder microsecond entries. Explain each denominator, especially the training convention for an input-token plus target-token pair.
- **b.** Calculate decoder-only speedup, then full-generation speedup including encoding and 128 decoding steps. Compare raw-time ratios with ratios from rounded table entries.
- **c.** Distinguish amortized time per output token from the time one request waits between tokens. Which numbers could be mistaken for per-request latency?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
