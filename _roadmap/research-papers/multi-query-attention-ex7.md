---
title: "Exercise 7: Derive incremental MHA cost"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 16
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Section 2.4.1 [P]

**Symbols.** b = sequences in a batch; n = query positions or generated steps; m = cached/key positions; d = model width; h = query heads; k = key/query width; v = value width. O describes an asymptotic upper growth bound; Theta describes a matching growth rate. These are not exact byte or latency measurements.

- **a.** At step t, how many cached K/V elements and projection-weight elements must be accessed under the paper's traffic model? Sum over n decoding steps.
- **b.** Recover the memory-access-to-arithmetic ratio. Which part depends on batch size and which on sequence length?
- **c.** Check the printed cache-size equality against the tensor shapes rather than accepting it. Compare a growing cache with one padded to a fixed maximum length.

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
