---
title: "Exercise 1: Build a simple prefill and decode system with vLLM and LMCache"
subject: research-papers
stage: "LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference"
order: 3
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

Status: recorded during the reading on 26 November 2026. To be built after the paper is finished.

**Context.** Usually one vLLM instance processes the prompt and writes the answer. The aim is to split these two jobs and see how the KV cache passes from one instance to the other.

**Problem.** Build a simple inference system with two vLLM instances. The first instance processes the user's prompt (prefill). The second instance writes the answer (decode). LMCache carries the KV cache between the two. The second instance must use the KV cache made by the first, and must not process the full prompt again.

```text
User request
    |
    v
vLLM Instance A (Prefill)
    |
    |  KV cache
    v
LMCache
    |
    |  KV cache
    v
vLLM Instance B (Decode)
    |
    v
Final response
```

**Tasks.**

- [ ] Deploy two vLLM instances with the same model configuration, on separate GPUs if possible.
- [ ] Configure instance A to do prefill.
- [ ] Configure instance B to do decode.
- [ ] Connect both instances with LMCache.
- [ ] Send a request through the system.
- [ ] Check that instance A makes the KV cache and instance B receives and uses it.
- [ ] Check that instance B does not recompute the full prompt.
- [ ] Compare the speed with a normal single-instance vLLM setup.

**What I should learn.** How prefill and decode can run apart, how the KV cache moves between them, and how to prove that the second instance really reuses the cache it received.

**Done when.**

- The system returns a response for the request.
- Prefill and decode each run on their own instance.
- Logs or measurements show that the KV cache was moved and reused.
- I can explain the speed difference between the two-instance setup and the normal setup.

The model, the GPUs, the software versions and the transfer path are to be chosen when building it. Nothing has been built or measured yet.

## Material

- [LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference](https://arxiv.org/abs/2510.09665v2)
- [LMCache code](https://github.com/LMCache/LMCache)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
