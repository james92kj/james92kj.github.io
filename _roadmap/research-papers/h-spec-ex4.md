---
title: "Exercise 4: Compare the context sources"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 18
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

Compare three setups for giving the drafter context from the target:

1. Target-KV reuse only.
2. Last-token hidden state only.
3. Both together.

A way to do it in steps:

- [ ] Reproduce direct target-KV reuse in DFlash and check acceptance by draft position.
- [ ] Note the drop at later positions.
- [ ] Add only the last-token hidden state.
- [ ] Combine the two and see whether the hybrid fixes the drop.

**What I should learn.** Whether the two context sources really add to each other.

## Material

- [H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
