---
title: "Sliding-window layers: memory waste and prefix hits"
subject: kv-cache
stage: "Today's model designs"
order: 5
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** Some models mix full-attention layers with sliding-window layers. How much KV memory is wasted when every layer is treated the same, and how do prefix hits behave when memory is tight?

**Why it matters.** For a sliding-window layer, a prefix can still hit after its early tokens were evicted. So the right eviction order differs by layer type inside one model.

**What the paper showed.** The paper builds a memory manager that knows which layers need which tokens.

**What is new here.** The same measurement on a current serving engine version.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [Jenga: Effective Memory Management for Serving LLM with Heterogeneity](https://arxiv.org/abs/2503.18292) (arXiv 2503.18292)

## Attempts

None yet.

## Final solution

Not written yet.
