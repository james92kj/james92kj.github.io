---
title: "Exercise 2: Implement the speculative decoding latency equation"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 16
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

Marked while reading Equation 1 of the paper.

Measure the three terms, then compute the average time per generated token:

```text
L_sd = (T_D(k) + T_T) / τ
```

- [ ] Measure T_D(k): the time for the drafter to produce k tokens.
- [ ] Measure T_T: the time for the target to check them.
- [ ] Measure τ: the mean accepted length, counting the bonus token.
- [ ] Compute L_sd from the three.

**What I should learn.** How drafter runtime and acceptance together set the average latency per generated token.

## Material

- [H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
