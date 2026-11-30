---
title: "Exercise 3: Reproduce direct target-KV reuse"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 17
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

Change a block drafter so it reuses the target model's keys and values directly, and does not build its own drafter-side KV cache. Compare it with the usual hidden-state-based KV injection.

- [ ] Measure conditional acceptance by draft position.
- [ ] Measure the mean accepted length.
- [ ] Measure drafter runtime.
- [ ] Measure memory use.

**What I should learn.** See for myself the drop in draft quality at later positions. That drop is what leads to the next idea in H-Spec.

Do the KV injection baseline (Exercise 1) first. It is what this exercise is compared against.

## Material

- [H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
