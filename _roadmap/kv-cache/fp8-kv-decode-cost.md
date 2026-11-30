---
title: "When does FP8 KV make decode slower?"
subject: kv-cache
stage: "KV across hardware"
order: 6
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** On each GPU type, does an 8-bit KV make long-context decode faster or slower? How much of the time goes to converting the KV back?

**Why it matters.** A smaller KV is not always faster. The step that converts it back can cost more than the memory traffic it saves.

**What the paper showed.** The paper shows that the conversion step can be the larger cost on long sequences. Its fix is to compute on the compressed KV directly.

**What is new here.** The same measurement per GPU vendor, NVIDIA and AMD.

**Needs.** 1 NVIDIA GPU and 1 AMD GPU.

**Needs first.** Do keys have outlier channels on today's model designs?

## Material

- [HACK: Homomorphic Acceleration via Compression of the Key-Value Cache for Disaggregated LLM Inference](https://arxiv.org/abs/2502.03589) (arXiv 2502.03589)

## Attempts

None yet.

## Final solution

Not written yet.
