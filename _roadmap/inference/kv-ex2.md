---
title: "Exercise 2: measure memory growth per token"
subject: inference
stage: KV cache
order: 3
kind: exercise
status: doing   # later | doing | done
next_action: Rerun with batch size 8 and plot bytes per token.
---

*Sample notes, to be replaced.*

## Where I stopped

- **Understood:** the cache adds one key and one value vector per head, per layer, for every token. Growth is linear.
- **Still investigating:** measured memory is higher than the formula. Allocator overhead, or is the cache copied each step?

## What to do

For a decoder-only model, work out how much memory the KV cache adds for each generated token. Then measure it on the decoder from exercise 1 and explain any gap.

- [x] Write the formula for cache bytes per token
- [x] Instrument the exercise 1 decoder to log cache size
- [ ] Measure at batch sizes 1, 8 and 32
- [ ] Explain the gap between formula and measurement

## Material

- Notes: [why decoding recomputes attention](../kv-read/)
- Code: [exercise 1 solution](../kv-ex1/)

## Attempts

### Attempt 2

**Tried:** logged cache tensor sizes after every decoding step at batch size 1.

**Result:** growth is linear, but higher than the formula predicts.

### Attempt 1

**Tried:** derived the formula on paper.

**Result:** bytes per token = 2 × layers × heads × head dimension × bytes per value.

## Final solution

Not written yet.
