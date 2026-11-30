---
title: "Storing hidden states instead of KV: does the saving hold with grouped-query attention?"
subject: kv-cache
stage: "Today's model designs"
order: 1
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** For plain multi-head attention, grouped-query attention and latent attention models, is a stored hidden state smaller or larger than the KV? Is rebuilding the KV from it faster than loading the KV?

**Why it matters.** A storage saving reported by a paper can depend on the attention design of the model.

**What the paper showed.** The paper stores hidden states and rebuilds the KV from them. With plain multi-head attention the hidden state is half the size of keys plus values, so storing it wins.

**What is new here.** With grouped-query attention the model has few KV heads, so keys plus values can be smaller than the hidden state. The same trick may then store more, not less.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [Fast State Restoration in LLM Serving with HCache](https://arxiv.org/abs/2410.05004) (arXiv 2410.05004)

## Attempts

None yet.

## Final solution

Not written yet.
