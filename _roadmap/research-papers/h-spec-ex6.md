---
title: "Exercise 6: Causal correction in parallel drafting"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 20
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

A block-parallel drafter predicts all positions at once, so it loses some of the link between one token and the next. The thing to study is the DSpark Markov head, which adds some of that link back.

- [ ] Start with a pure parallel block drafter.
- [ ] Record draft quality, mainly acceptance by draft position.
- [ ] Add a lightweight causal-correction head.
- [ ] Measure acceptance, drafter latency and the overall speed-up again.
- [ ] Decide whether the extra sequential link improves quality enough to pay for its runtime.

**Core question.** How much causal structure has to be added back before the advantage of drafting in parallel starts to disappear?

## Material

- [H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
