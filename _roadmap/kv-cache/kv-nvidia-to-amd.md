---
title: "KV made on NVIDIA, used on AMD, and back"
subject: kv-cache
stage: "KV across hardware"
order: 4
kind: experiment
status: doing   # later | doing | done
next_action: "Repeat the same exchange through a serving engine and a KV store. First check that the KV store runs on the AMD build."
---

## Where I stopped

- **Understood:** how to set up the test. Each machine saves its own caches, the caches are exchanged, and a moved cache is judged against the normal difference between healthy runs.
- **Still investigating:** whether the answer is the same through a serving engine and a KV store, and with two GPUs per side.

## What to do

**Question.** A KV cache is made on an NVIDIA GPU and then used on an AMD GPU, and the reverse. Is the result no worse than the two GPUs each making their own cache?

**Why it matters.** If a cache made on one vendor is safe to use on the other, a mixed set of GPUs can share one cache store. If not, each vendor needs its own store, and a request that moves between them loses its cache.

**What the paper showed.** No paper tests this. The closest ones are listed under Material. The two vendors add numbers in a different order, so their KV numbers differ slightly, and nobody has measured whether a moved cache is as good as a local one.

**What is new here.** The whole question. The comparison is "cache moved" against "no cache moved", because the difference between two vendors with no move is noise that is already accepted.

**Must match on both sides before any run:** the model files (same revision), 16-bit weights and 16-bit KV, the tokenizer, and the token ids of every prompt.

**Needs.** 1 NVIDIA GPU and 1 AMD GPU.

**Needs first.** The three steps above. They give the normal range and the checks.

## Material

- [Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501) (arXiv 2506.09501)
- [TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference](https://arxiv.org/abs/2501.16007) (arXiv 2501.16007)
- [HBM Is Not All You Need: Efficient Disaggregated LLM Serving across Memory-heterogeneous Accelerators](https://arxiv.org/abs/2606.29986) (arXiv 2606.29986)

## Attempts

### Attempt 1: plain PyTorch, both directions

**Tried:** One NVIDIA GPU and one AMD GPU. Same model files, same prompts, same PyTorch version on both sides. Each side saved its caches, the caches were exchanged, and each side ran healthy cases and moved-cache cases for every prompt.

**Result:** The runs finished in both directions. Numbers are not written here yet.

### Attempt 2: wider run

**Tried:** More short prompts, four long prompts, a 32-bit pass, caches broken on purpose as a control, and a maths accuracy score.

**Result:** The runs finished. Numbers are not written here yet.

## Final solution

Not written yet.
