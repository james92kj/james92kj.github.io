---
title: "How far do the KV tensors drift when nothing is wrong?"
subject: kv-cache
stage: "KV across hardware"
order: 2
kind: experiment
status: later   # later | doing | done
next_action: "Take the KV saved by the output drift runs and compare it layer by layer."
---

## Where I stopped

- **Understood:** the compare script already reports the KV difference per layer, keys and values apart.
- **Still investigating:** the per-layer numbers have not been written up as their own result.

## What to do

**Question.** For the same model and prompt, how different are the KV tensors made by two healthy setups, layer by layer? Is the KV difference an early sign that the answer will differ?

**Why it matters.** A shared KV store can check a tensor before it uses it. That check needs a limit for "this difference is normal".

**What the paper showed.** No paper measures this. The setups come from the nondeterminism paper, which looks at output tokens and probabilities only and never at the KV tensors.

**What is new here.** The whole question: how big the difference is inside the cache, which layers carry it, and whether keys or values differ more.

**Needs.** 1 GPU for the first part. 2 different GPU types for the full run.

**Needs first.** How far do outputs drift when nothing is wrong? It uses the same runs, with the KV saved.

## Material

- [Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501) (arXiv 2506.09501)

## Attempts

None yet.

## Final solution

Not written yet.
