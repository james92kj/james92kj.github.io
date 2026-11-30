---
title: "Is transfer time set by the number of transfer calls or by the bytes?"
subject: kv-cache
stage: "Moving KV between nodes"
order: 1
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** When a KV cache is sent from one node to another, how much of the time is overhead per transfer call, and how much is the bytes themselves? How much do block size and memory layout change it?

**Why it matters.** A transfer that looks limited by the link is often limited by the count of small calls.

**What the paper showed.** The paper cuts the transfer time by changing the memory layout so the KV goes out in far fewer calls.

**What is new here.** Measured with a small transfer script of my own, with no serving engine.

**Needs.** No GPU. Two machines with RDMA network cards.

**Needs first.** A transfer script for the two machines.

## Material

- [FlowKV: A Disaggregated Inference Framework with Low-Latency KV Cache Transfer and Load-Aware Scheduling](https://arxiv.org/abs/2504.03775) (arXiv 2504.03775)

## Attempts

None yet.

## Final solution

Not written yet.
