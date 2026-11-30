---
title: "Compute the front of the prompt while the back is loading"
subject: kv-cache
stage: "Moving KV between nodes"
order: 4
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** For each prompt length and link speed, where should the prompt be split between computing and loading? How much does the split beat the better of load only and compute only?

**Why it matters.** "Load or recompute" is the wrong question when both can run at the same time.

**What the paper showed.** The paper computes the KV from the front of the prompt while it loads the KV from the back, and stops where the two meet. The best split moves with GPU load and link speed.

**What is new here.** Where the split sits on different hardware, measured with the plain PyTorch script.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [Compute Or Load KV Cache? Why Not Both?](https://arxiv.org/abs/2410.03065) (arXiv 2410.03065)

## Attempts

None yet.

## Final solution

Not written yet.
