---
title: "Tool calls: discard, keep or swap the paused KV?"
subject: kv-cache
stage: "Agent tool calls"
order: 1
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** An agent pauses while a tool runs. Its KV can be thrown away, kept on the GPU or moved to CPU memory. How much does each choice waste, and at which pause length does the best choice change?

**Why it matters.** A paused request holds GPU memory that other requests could use.

**What the paper showed.** The paper finds that none of the three simple choices is good on its own. The best one depends on the pause length and the context size of each request.

**What is new here.** The same measurement on a realistic agent trace.

**Needs.** 1 GPU.

**Needs first.** A realistic agent trace to replay.

## Material

- [InferCept: Efficient Intercept Support for Augmented Large Language Model Inference](https://arxiv.org/abs/2402.01869) (arXiv 2402.01869)

## Attempts

None yet.

## Final solution

Not written yet.
