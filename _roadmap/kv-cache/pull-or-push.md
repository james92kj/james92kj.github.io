---
title: "Pull or push: does it change the usable link speed?"
subject: kv-cache
stage: "Moving KV between nodes"
order: 2
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** What share of the raw link speed does a KV transfer reach? Does it change when the receiver pulls the KV, compared with the sender pushing it?

**Why it matters.** Who starts the copy decides where memory sits idle, and how much of the link is really used.

**What the paper showed.** The paper shows that the same RDMA link can carry much more KV, depending only on how transfers are described and started. It has the receiver pull.

**What is new here.** Both modes measured on the same two machines with the same script.

**Needs.** No GPU. The same two machines.

**Needs first.** Is transfer time set by the number of transfer calls or by the bytes?

## Material

- [KVDirect: Distributed Disaggregated LLM Inference](https://arxiv.org/abs/2501.14743) (arXiv 2501.14743)

## Attempts

None yet.

## Final solution

Not written yet.
