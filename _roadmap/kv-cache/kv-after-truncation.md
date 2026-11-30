---
title: "Does stored KV survive context truncation?"
subject: kv-cache
stage: "Today's model designs"
order: 2
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** When a long chat is cut at the front, can the stored KV of the kept tokens still be used if their positions are applied again on load?

**Why it matters.** Without this, every truncation throws the whole stored cache away.

**What the paper showed.** The paper says the KV of the kept tokens is almost right after truncation and only the positions are wrong. It stores the KV without positions so it stays valid.

**What is new here.** The same test on grouped-query and latent attention models.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [Cost-Efficient Large Language Model Serving for Multi-turn Conversations with CachedAttention](https://arxiv.org/abs/2403.19708) (arXiv 2403.19708)

## Attempts

None yet.

## Final solution

Not written yet.
