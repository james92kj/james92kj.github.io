---
title: "Prefill on NVIDIA, decode on AMD, and the reverse"
subject: kv-cache
stage: "KV across hardware"
order: 7
kind: experiment
status: later   # later | doing | done
next_action:
---

## What to do

**Question.** One engine reads the prompt on an NVIDIA GPU and hands the KV to a second engine that writes the answer on an AMD GPU, and the reverse. Does the handoff work, do the answers stay inside normal noise, and when does it pay off?

**Why it matters.** This is the live version of the NVIDIA to AMD step. That step moves a stored cache. This one hands the cache over inside a running pipeline.

**What the paper showed.** No paper tests this.

**What is new here.** The whole question.

**Needs.** 1 NVIDIA GPU and 1 AMD GPU.

**Needs first.** KV made on NVIDIA, used on AMD, and back. This step reuses its match list and its checks.

## Material

- No paper tests this.

## Attempts

None yet.

## Final solution

Not written yet.
