---
title: "At what prompt length does sending KV beat recomputing it?"
subject: kv-cache
stage: "Moving KV between nodes"
order: 3
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** For a given model and link, at what prompt length does sending the KV take less time than computing it again on the other side?

**Why it matters.** Sharing a KV between nodes only pays off when moving it is faster than recomputing it.

**What the paper showed.** The paper reports that on ordinary cloud networks, splitting prefill and decode can be slower than not splitting, because the transfer takes longer than the prefill.

**What is new here.** The break-even point worked out from my own transfer numbers and my own prefill timings.

**Needs.** 1 GPU, plus the numbers from the transfer calls step.

**Needs first.** Is transfer time set by the number of transfer calls or by the bytes?

## Material

- [SmartGen: Seamless Disaggregated LLM Inference with Selective KV Cache Transfer](https://arxiv.org/abs/2607.28150) (arXiv 2607.28150)

## Attempts

None yet.

## Final solution

Not written yet.
