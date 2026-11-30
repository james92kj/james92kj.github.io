---
title: "RAG chunks in any order: which tokens must be recomputed?"
subject: kv-cache
stage: "Today's model designs"
order: 3
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** Retrieved chunks are cached one by one and then joined in a new order. Which tokens have a KV that is far from a full recompute, and how small a share has to be recomputed to keep the answer quality?

**Why it matters.** Prefix caching only helps when the start of the prompt repeats. Retrieved chunks arrive in a different order each time.

**What the paper showed.** The paper finds that few tokens need fixing, and the same tokens stay far off from layer to layer. So one layer's choice can guide the next.

**What is new here.** The same measurement on current model designs.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion](https://arxiv.org/abs/2405.16444) (arXiv 2405.16444)

## Attempts

None yet.

## Final solution

Not written yet.
