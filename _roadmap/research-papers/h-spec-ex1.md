---
title: "Exercise 1: Conventional KV injection for a block drafter"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 15
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

Implement the usual KV injection path of a block drafter and measure what it costs, before trying the change H-Spec makes. The full plan, as I saved it, is in the numbered sections below.

## 1. Goal

Implement the **conventional hidden-state-based KV injection path** used by block drafters such as DFlash, before attempting H-Spec's optimization.

The purpose is to understand, from code and measurements, why H-Spec treats the drafter-side KV cache as a systems bottleneck.

The baseline data path is:

```text
Target prefix
    ↓
Target hidden states at prefix positions
    ↓
Cross-layer fusion / projection
    ↓
Drafter-side K and V tensors
    ↓
Separate drafter-side KV cache
    ↓
Block drafter attends to this cache
    ↓
Predict k future tokens in parallel
```

## 2. Why We Are Doing This

Reading that a second KV cache is expensive is useful, but implementing it should make the cost concrete.

This exercise should answer:

1. Where exactly is the drafter-side KV cache created?
2. Which target hidden states feed the projection?
3. What tensor shapes are produced for K and V?
4. How much extra memory is allocated per request and per token?
5. How much time is spent projecting and writing these KVs?
6. How does that overhead change with:
   - context length,
   - concurrency,
   - draft length?
7. How does the drafter consume the injected KVs during block-parallel prediction?

The important outcome is not merely to reproduce a working drafter. It is to understand the **cost that motivates H-Spec's design**.

## 3. Hypothesis

Conventional hidden-state-based KV injection should provide strong target-model conditioning for the drafter, but it introduces:

- an additional per-request KV cache,
- projection cost,
- KV-write cost,
- memory usage that grows with sequence length,
- increasing serving overhead as concurrency rises.

This is the baseline that H-Spec later tries to remove.

## 4. Minimal Scope

Do **not** implement H-Spec yet.

For this exercise, implement only:

```text
Target hidden states
        ↓
Projection
        ↓
Drafter-side KV cache
        ↓
Block-drafter attention
```

Do not yet add:

- direct target-KV reuse,
- last-token-hidden-state injection,
- Mamba,
- hybrid Mamba-attention,
- Markov / causal correction.

Those should remain separate follow-up exercises.

## 5. Suggested Starting Point

Use a DFlash-style block drafter if possible, because H-Spec uses DFlash as the representative baseline for this mechanism.

A simplified prototype is also acceptable if reproducing the full training stack is initially too expensive.

The first version only needs to make the data flow visible and measurable.

## 6. Implementation Steps

### Step 1 — Capture target hidden states

For a request with prefix length `N`, collect hidden states from the target layers selected for context injection.

Conceptually:

```python
target_hidden_states[layer_id]  # [batch, N, hidden_dim]
```

First verify:

- selected layer IDs,
- tensor shapes,
- dtype,
- device,
- whether hidden states remain resident after the target pass.

### Step 2 — Fuse selected target-layer representations

If multiple target layers are used, combine their hidden states using the same style of fusion as the baseline.

Conceptually:

```python
fused = fuse([
    h_layer_1,
    h_layer_2,
    ...,
    h_layer_m,
])
```

Record:

- input tensor sizes,
- output size,
- fusion latency.

### Step 3 — Project hidden states into drafter K/V

Apply learned projections that convert target hidden representations into the K/V dimensions expected by the drafter attention layers.

Conceptually:

```python
K_draft = proj_k(fused)
V_draft = proj_v(fused)
```

Inspect:

```text
K_draft.shape
V_draft.shape
```

Understand exactly which dimensions correspond to:

- batch,
- sequence,
- KV heads,
- head dimension.

### Step 4 — Materialize the drafter-side KV cache

Store the projected K/V tensors separately from the target model's own KV cache.

At this point, explicitly verify that there are now **two context stores**:

```text
Target KV cache
+
Drafter-side KV cache
```

Measure the additional bytes allocated.

### Step 5 — Use the injected cache during drafting

Run the block drafter over `k` future positions.

The draft-position queries should attend to:

1. the injected prefix K/V context,
2. any block-local context required by the drafter architecture.

Verify that removing the injected KVs substantially changes or degrades the drafter outputs. This confirms that the drafter is actually consuming the injected context.

## 7. Instrumentation

Add timing around at least these stages:

```text
target hidden-state capture
cross-layer fusion
K/V projection
KV-cache write/materialization
drafter forward pass
```

Useful measurements:

```text
kv_injection_ms
draft_forward_ms
draft_kv_bytes
target_kv_bytes
peak_gpu_memory
```

## 8. Experiments

### Experiment A — Context-length scaling

Hold concurrency fixed.

Test several prefix lengths, for example:

```text
1K
4K
16K
32K
```

Measure:

```text
drafter KV memory
KV injection latency
total drafter latency
```

Expected question:

> Does the drafter-side KV cost grow roughly with prefix length?

### Experiment B — Concurrency scaling

Hold the approximate context length fixed.

Test:

```text
C = 1, 4, 8, 16, 32, ...
```

Measure:

```text
aggregate drafter KV memory
KV injection latency
throughput
peak GPU memory
```

Expected question:

> At what concurrency does the extra drafter-side state become operationally significant?

### Experiment C — Cost breakdown

Measure the fraction of drafter time spent in:

```text
fusion
projection
KV write
actual draft computation
```

This separates **model compute** from **context-injection overhead**.

## 9. Metrics

Primary metrics:

- drafter-side KV bytes per token,
- total drafter-side KV memory per request,
- KV injection latency,
- drafter forward latency,
- peak GPU memory,
- throughput under concurrency.

Optional speculative-decoding metrics:

- mean accepted length (MAL / τ),
- conditional acceptance by draft position,
- end-to-end inter-token latency.

## 10. Success Criteria

This exercise is successful when you can point to the code and answer:

> "This tensor is the target hidden state."

> "This operation converts it into drafter K/V."

> "This allocation is the separate drafter-side KV cache."

> "This attention operation consumes that cache."

> "This is how many bytes and milliseconds the mechanism costs."

The goal is **mechanistic understanding**, not merely reproducing benchmark numbers.

## 11. Expected Learning

After completing this exercise, you should understand why H-Spec asks:

> Why maintain a second KV cache if the target model already has one?

That leads naturally to the next exercise:

**Direct target-KV reuse**

where the separate hidden-state-derived drafter KV cache is removed and the drafter attends directly to the target model's existing KVs.

The important follow-up is then to measure the trade-off:

```text
memory / runtime savings
vs.
draft-quality degradation at later positions
```

## 12. Out of Scope for This Exercise

Keep the following separate:

- direct target-KV reuse,
- last-token hidden-state-only conditioning,
- hybrid target-context injection,
- Mamba state initialization,
- causal correction / Markov head,
- full H-Spec architecture.

Each should become its own exercise after this baseline is understood.

## 13. Research Questions to Keep Open

1. Why do projected hidden states provide better draft conditioning than direct target-KV reuse alone?
2. Which part of the hidden-state representation is lost when only raw target KVs are reused?
3. How much of the conventional baseline's cost comes from memory capacity versus KV writes versus projection compute?
4. At what concurrency does the drafter-side cache become the dominant practical problem?
5. Can the drafter reuse only part of the target context and retain most of the acceptance quality?

## Next Exercise

**Direct target-KV reuse in DFlash**

Start only after this baseline has been profiled and understood.

## Material

- [H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197), Section 2 (KV injection in block drafting; the limit of drafter-side KV overhead) and Section 3.1 (DFlash with direct target-KV reuse)
- Saved on 30 September 2026. It is a plan with research questions. No experiment has been run for it.

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
