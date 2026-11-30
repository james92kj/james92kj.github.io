---
title: "Exercise 11: Find where decoding time goes"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 20
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Earlier requested performance exercise; connects Sections 2-3 to serving

- **a.** Draw one decoding-step timeline: projections, cache writes/reads, attention computation, feed-forward work, and other serving overhead. Which parts does MQA change?
- **b.** Using arithmetic count and bytes moved, estimate ideal compute-time and memory-time lower bounds for a chosen device. Why are these not measured latency?
- **c.** Benchmark comparable MHA/MQA attention implementations across batch sizes and context lengths. Specify precision, warmup, synchronization, repetitions, latency statistics, and cache allocation.
- **d.** Check whether the implementation physically repeats shared K/V. Report memory use, latency, and throughput separately, and explain discrepancies from your estimates.

## Material

- [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
