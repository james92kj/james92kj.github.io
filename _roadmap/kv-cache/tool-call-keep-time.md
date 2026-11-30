---
title: "How long to keep an agent's KV after a tool call"
subject: kv-cache
stage: "Agent tool calls"
order: 2
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** For each tool, how long should the KV be kept after the call starts so that the total delay of the agent is smallest? How does one keep time per tool compare with one fixed keep time?

**Why it matters.** Keeping the KV too long wastes memory. Dropping it too early makes the agent pay again.

**What the paper showed.** The paper points out that dropping the KV costs more than the recompute. The resumed turn also waits behind newer requests, and counting that wait changes the best keep time a lot.

**What is new here.** Keep times measured on a realistic agent trace.

**Needs.** 1 GPU.

**Needs first.** Tool calls: discard, keep or swap the paused KV?

## Material

- [Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live](https://arxiv.org/abs/2511.02230) (arXiv 2511.02230)

## Attempts

None yet.

## Final solution

Not written yet.
