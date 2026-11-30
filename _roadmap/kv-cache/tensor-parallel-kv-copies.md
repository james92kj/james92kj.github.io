---
title: "Does tensor parallelism copy the KV?"
subject: kv-cache
stage: "Today's model designs"
order: 6
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** When a model with few KV heads is split over more GPUs, do the extra GPUs add KV capacity, or do they only hold copies? How much does splitting the KV by sequence get back, and what does it cost per output token?

**Why it matters.** Adding GPUs is the usual answer to running out of KV memory. For these models it may add nothing.

**What the paper showed.** The paper shows the copies and proposes splitting the KV along the sequence. Its results come from simulation only.

**What is new here.** The same measurement on real GPUs.

**Needs.** 8 GPUs.

**Needs first.** Nothing.

## Material

- [Helix Parallelism: Rethinking Sharding Strategies for Interactive Multi-Million-Token LLM Decoding](https://arxiv.org/abs/2507.07120) (arXiv 2507.07120)

## Attempts

None yet.

## Final solution

Not written yet.
