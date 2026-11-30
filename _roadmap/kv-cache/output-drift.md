---
title: "How far do outputs drift when nothing is wrong?"
subject: kv-cache
stage: "KV across hardware"
order: 1
kind: experiment
status: later   # later | doing | done
next_action: "Run the same prompts on one NVIDIA GPU and one AMD GPU, then compare the saved files."
---

## Where I stopped

- **Understood:** why two healthy machines can give different answers. Worked by hand, see Attempt 1.
- **Still investigating:** the real normal range on GPUs, in 16-bit, across the two vendors.

## What to do

**Question.** Run the same model on the same prompts on two healthy machines. How often do the answers differ, and at which token do they first differ?

**Why it matters.** Every later test in this section asks "did reusing a KV cache change the answer?". That question has no meaning until the normal difference between two healthy machines is known.

**What the paper showed.** The paper shows that answers change with batch size, number of GPUs and GPU type, even with greedy decoding. The effect is large in 16-bit and close to zero in 32-bit. It tested two NVIDIA GPU types only.

**What is new here.** The same test across GPU vendors: NVIDIA against AMD.

**Needs.** 1 GPU for the first part. 2 different GPU types for the full run. They do not have to be free at the same time.

**Needs first.** Nothing.

## Material

- [Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501) (arXiv 2506.09501)

## Attempts

### Attempt 1: by hand

**Tried:** Addition on paper with one rule: after every single addition, round to 3 significant digits. This stands in for a GPU that keeps a fixed number of digits.

| Step | Numbers | Result |
| --- | --- | --- |
| Order of addition | 100, 0.4, 0.4 | (100 + 0.4) + 0.4 = 100. 100 + (0.4 + 0.4) = 101. True total 100.8 |
| One model score | products 100, 0.4, 0.4, 0.4 | Left to right = 100. Right to left = 101. True total 101.2 |
| Picking a word | "Paris" = 100 plus five times 0.4. "London" = 101 | Left to right: Paris = 100, so London wins. Right to left: Paris = 102, so Paris wins |

**Result:**

- A small number added to a big number can be lost. Whether it is lost depends on the order of addition.
- GPUs do not add in one fixed order. The order changes with batch size, GPU type and GPU vendor.
- A small difference in a score can change which word is picked.
- After one word differs, the model reads its own different word, so everything after it differs. This is why the test records the position of the first difference.

### Attempt 2: scripts and dry run

**Tried:** Three plain PyTorch scripts, with no serving engine. One runs the prompts and saves the output tokens, the top-5 probabilities per step and the KV tensors. One compares two runs. One says whether a test run is inside or outside the normal range. The prompt file is frozen. Dry run on a laptop with a small model.

**Result:** The dry run passed. The GPU runs for this step are not done yet.

## Final solution

Not written yet.
