---
title: "Read: H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
subject: research-papers
stage: "H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Read the rest of section 3, then the training setup and the evaluation."
---
## Paper

[H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache](https://arxiv.org/abs/2609.24197) · [PDF](https://arxiv.org/pdf/2609.24197)

## Notes

Discussed from 29 September to 3 October 2026, over several sessions. Covered: the introduction, the background (section 2), the direct KV reuse test (3.1), hybrid context injection (3.2) and the H-Spec design up to Figure 5 (3.3). The rest of the method, the training and the evaluation were not read. These notes cover what was discussed, not the whole paper.

#### 1. The paper in one paragraph

"H-Spec: Parallel Speculative Decoding Without a Drafter-Side KV Cache", arXiv 2609.24197.

A small model, the drafter, guesses several next tokens. The big model, the target model, checks them. This is speculative decoding. Newer drafters guess a whole block of tokens at once. To guess well, they build a second KV cache for every request. A KV cache is the saved keys and values of earlier tokens, which attention reads back. That second cache costs GPU memory. The paper removes it: the drafter reads the target's own KV cache, and gets one extra summary vector so its guesses stay good.

#### 2. Speculative decoding and its cost

- One step: the drafter proposes k tokens. The target checks all of them in one forward pass. Then the target adds one token of its own, the bonus token. The next step starts from the longer text.
- Acceptance means the target agrees with a drafted token. It goes left to right and stops at the first wrong token. If the draft is A B C D and C is wrong, A and B are kept and D is dropped too.
- It is an inference technique. It changes how a trained model is run, not how it is trained. The target's output distribution stays the same.

```text
L_sd = (T_D(k) + T_T) / τ
```

| Term | Plain meaning |
| --- | --- |
| L_sd | Time paid per generated token, on average |
| T_D(k) | Time for the drafter to produce k tokens |
| T_T | Time for the target to check them |
| τ (tau) | Mean accepted length: accepted draft tokens plus the bonus token, averaged over many steps. Between 1 and k + 1 |

The formula is an average over many steps. It is not computed per step.

The trade-off is draft cost against acceptance. A drafter that is too cheap guesses badly, so more tokens are rejected. A drafter that is too heavy takes so long that the speed-up is lost. "Lightweight" means cheap to run overall, not only fewer parameters.

#### 3. Two ways to draft

| | Autoregressive drafter | Block-diffusion drafter |
| --- | --- | --- |
| How it drafts | Token 1, then 2, then 3, each using the ones before | All k positions in one forward pass |
| Draft time T_D(k) | Higher | Lower |
| Link between draft tokens | Strong | Weaker |

- DFlash is the name of one existing drafter. Block diffusion is the kind of drafter it is. The paper uses DFlash as its representative block drafter. It is a stack of Transformer layers with attention and MLP modules.
- A block drafter starts from masked positions. A mask is a placeholder for a token that is not known yet: `The brown fox [MASK] [MASK] [MASK] [MASK]`.
- Causal dependency means each token is chosen knowing the real tokens before it. Drafting in parallel weakens this. Position 4 does not know what position 3 will be.
- Other drafters named: Domino and DSpark. They keep the parallel draft and add a small sequential correction on top. P-Eagle is another parallel drafter the paper compares against.
- This is safe because the target still checks every draft token.

#### 4. KV injection and what it costs

The prefix is everything already accepted: the prompt at first, then the prompt plus the accepted tokens. KV injection happens before the drafter guesses the next block.

```text
target hidden states at every prefix position
  -> fuse and project
  -> new keys and values
  -> stored in a separate drafter-side KV cache
  -> the drafter attends to them while guessing the block
```

- A hidden state is the vector a layer produces for one token position. DFlash takes them from five selected target layers.
- It is not a copy of the target's KV cache. It is a new cache made from hidden states.
- "Strong target conditioning" means the drafter's guesses are guided by what the target computed for the prefix.
- Every request keeps its own extra cache, so memory and KV writes grow with the number of requests running at once. The paper reports per-token KV memory rising to 1.1 to 1.8 times the target-only amount. For Qwen3-8B: 144 KiB per token for the target plus 20 KiB for the drafter. KV injection time per step on Qwen3-8B grows 4.7 times from 4 to 128 concurrent requests.

The paper's question: can a parallel drafter keep strong target conditioning without the drafter-side KV cache?

#### 5. First try: reuse the target's KV cache directly

The authors change one thing in DFlash: how it gets context. Each drafter layer reads the KV cache of one selected target layer, in place. Nothing is projected and nothing is written. The drafter's own attention attends directly to the target's keys and values.

| | Vanilla DFlash | DFlash with direct reuse |
| --- | --- | --- |
| Context source | Hidden states, projected into new keys and values | The target's existing keys and values |
| Drafter-side KV cache | Yes, per request | None |
| Extra memory and KV writes | Yes, grow with concurrency | Removed |
| Acceptance at draft positions 0 and 1 | Baseline | Within -2.07 to +1.91 percentage points |
| Acceptance at positions 2, 4, 6 | Baseline | Behind by up to 6.3, 12.5, 16.5 percentage points |

A speed comparison of these two versions was not discussed.

Words in this section:

- "Vanilla" means the original version. Vanilla KV injection is DFlash's original way of giving context to the drafter.
- "Both trained under a matched recipe" means the two versions were trained with the same setup, so the comparison is fair. The two versions are the original DFlash, which builds its own KV cache, and the modified DFlash, which uses the target's KV cache directly.
- DFlash is what gets changed. The keys and values themselves are not changed.
- The "H" in H-Spec appears to stand for "hybrid".

How to read Figure 4 (target: Qwen3-8B):

- The x-axis is the draft position, 0 to 6. It is the place inside one drafted block, not a step number.
- The y-axis is conditional acceptance: of the requests that reached this position, the share whose token here was accepted.
- Four workloads: GSM8K (grade school math), HumanEval (coding), MT-Bench (chat), BFCL (tool calling).
- Both lines fall to the right, because guessing further ahead is harder. The direct reuse line falls faster.
- A percentage point is the plain distance between two percentages. The early numbers carry a sign. The later numbers give only the size of the gap, and there direct reuse is the lower one.

The figure is placed there to show that the obvious fix fails. Direct reuse solves the memory problem and creates a draft quality problem.

#### 6. The fix: hybrid context injection

Two sources of target context, used together:

| Source | What it gives | Extra storage |
| --- | --- | --- |
| Target KV cache, reused in place | Detail for every position | None |
| Hidden state at the last input position only | One summary of the whole prefix | O(1): it does not grow with input length |

- Under causal attention, the last position has been shaped by every earlier token. That is why its hidden state works as a summary.
- "Last-token hidden state" is one vector of fixed size. "Last hidden state" usually means the final layer's output for all positions, which is a matrix. For a 1,000-token prompt, H-Spec takes one vector, from token 1,000.

#### 7. H-Spec: each source goes to the module that fits it

- The summary goes to Mamba. Mamba is a sequence model that keeps a fixed-size state, a running memory, and updates it at each position. A summary fits a state.
- The position-by-position detail goes to attention, which is built to look across stored positions.

Mamba's update: `S_i = A_i * S_(i-1) + B_i * x_i`. A_i controls how the old state is carried forward. B_i controls how the current input is written in. Both change with the input.

Building Mamba's first state:

1. Take the last-token hidden state from five evenly spaced target layers, the same layers the DFlash and DSpark baselines use (Qwen3 4B and 8B: 1, 9, 17, 25, 34).
2. Concatenate them, then apply two learned projections. A learned projection is a trainable matrix. The paper names no activation between them.
3. Do this once per drafter forward pass. The projection weights are shared across drafter layers.

Attention reuses the KV cache of the last three of those layers. H-Spec is one drafter model with four layers.

Mamba is recurrent, yet H-Spec still drafts in parallel. Each state depends on the one before, but the GPU does not have to compute them one by one. A parallel scan combines neighbouring steps at the same time, then combines the results. The discussion's example was a cumulative sum: 2, 3, 4, 5 gives 2, 5, 9, 14.

Every draft position starts from the same mask-token embedding. The outputs still differ, because each position receives a different incoming state.

#### 8. Figure 5 in order

```text
last-token hidden states -> fusion + projection -> Mamba's first state

anchor + masks -> Mamba -> attention (reads target KV) -> MLP
  -> hidden states -> logits -> causal correction
```

- The anchor is the known token at the start of the draft block. It is a normal token, not a special one.
- Each stage outputs one updated hidden state per draft position.
- Causal correction is DSpark's Markov head. It adjusts the logits at each draft position using the prediction at the position just before it.

#### 9. Results the introduction claims

- Batch size 1, three target models: mean accepted length up 5.0 to 13.3% over the best baseline, and inter-token latency speed-up better by 5.3 to 12.6%.
- Under vLLM serving: highest throughput and lowest KV cache use across concurrency levels.
- The baselines are P-Eagle, DFlash and DSpark, all reproduced under one training recipe.
- Figure 1 (Qwen3-8B, math workload, 8 to 128 concurrent requests) plots throughput against KV cache use. Upper left is best. Concurrency means requests in flight at once, not requests per second.
- "Pareto-dominates" means at least as good on every metric and better on at least one.

#### 10. Can H-Spec be used today? (checked on 2 October 2026)

This was a separate check, not part of the paper reading. The answers were true on the day they were checked.

| Question | What could be confirmed |
| --- | --- |
| Has someone implemented H-Spec? | Yes, the paper's authors. They trained it with Speculators |
| Has it run in vLLM? | Yes, in their research experiments, with 8 to 128 requests at once |
| Which target models? | Llama-3.1-8B-Instruct, Qwen3-4B and Qwen3-8B |
| Is it in standard vLLM releases? | Not confirmed. No H-Spec entry was found in the speculative decoding documentation or in the Speculators README |
| Is it in SGLang? | Not confirmed. No documented support was found |

So H-Spec is not something to switch on and benchmark today. No public trained drafter and no supported engine integration were found.

A model that already has speculative decoding is not automatically ready for H-Spec. H-Spec needs three things:

- a trained hybrid Mamba and attention drafter (the drafter is the smaller model that proposes tokens);
- engine support to read the target model's hidden states and to reuse its KV cache directly;
- key and value sizes in the drafter that match the target's.

So an existing EAGLE or MTP setup cannot be switched to H-Spec with a configuration flag.

What it would take to bring H-Spec to another model, such as a DeepSeek model. The main model's weights stay unchanged; the new drafter needs training.

| Work | What it means |
| --- | --- |
| 1. Adapt the architecture | Work out how the drafter's attention can read that model's KV cache. Match sizes, position encoding and cache layout. Extract the last-token hidden states that start the Mamba modules |
| 2. Train the drafter | Generate training responses and internal representations from the exact model checkpoint. Train the drafter to predict blocks of tokens that the target will accept |
| 3. Integrate into the engine | Drafter loading, access to target KVs and hidden states, block drafting, verification, handling rejected tokens, with batching |
| 4. Validate | Check that verification keeps the target's output distribution. Benchmark against speculation off and against the model's own speculative decoding: acceptance, latency, throughput and memory |

The biggest unknown is step 1. H-Spec was evaluated on ordinary Qwen and Llama targets. A model with a compressed attention cache may need a different attention implementation for the drafter. If that implementation expands or copies the cache, it could remove the memory saving. This is a risk to check, not a shown failure.

For reference, the paper used 100,000 samples and five training epochs. That is a number for reproducing the paper, not a recipe for another model.

A sensible order: first reproduce H-Spec on Qwen3-8B, which the paper evaluated, then try another model. Otherwise two unknown things are being debugged at once. A first milestone for a new model is a small feasibility check: can a small drafter read the model's existing cache directly and receive its last-token hidden states correctly?

GLM-5.2 is in the same position. It already has its own speculative decoding through MTP (multi-token prediction), so H-Spec there would be a separate research project with MTP as the baseline to beat.

#### Where I stopped

Finished: the introduction, section 2, sections 3.1 and 3.2, and the Figure 5 walk-through in 3.3. Left as black boxes: the parallel scan maths and Mamba-2's State Space Duality. Still to read: the rest of section 3, the training set-up, the evaluation and the appendix. Follow-up reading: DSpark, for the Markov head.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- Six exercises were marked during the reading. Exercise 1, the KV injection baseline, is the one to do first; it was written out as a full plan. The other five are shorter.
- No experiment has been run for any of them yet.
