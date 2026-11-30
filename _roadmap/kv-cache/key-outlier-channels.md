---
title: "Do keys have outlier channels on today's model designs?"
subject: kv-cache
stage: "KV across hardware"
order: 5
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** Do the keys of current open models show a few channels with much larger values than the rest? How does one scale for the whole tensor compare with one scale per channel at the same number of bits?

**Why it matters.** This pattern decides whether storing the KV in fewer bits works or fails.

**What the paper showed.** The paper finds that keys have outlier channels. The same number of bits can be close to lossless or useless, depending on how the values are grouped and whether they are taken before the position rotation (RoPE).

**What is new here.** The same check on current model designs, as the base for the FP8 step that follows.

**Needs.** 1 GPU.

**Needs first.** The plain PyTorch KV script.

## Material

- [KVQuant: Towards 10 Million Context Length LLM Inference with KV Cache Quantization](https://arxiv.org/abs/2401.18079) (arXiv 2401.18079)

## Attempts

None yet.

## Final solution

Not written yet.
