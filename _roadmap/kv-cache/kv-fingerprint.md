---
title: "A fingerprint that ignores hardware noise but catches a wrong KV"
subject: kv-cache
stage: "KV across hardware"
order: 3
kind: experiment
status: later   # later | doing | done
next_action: "Work hand step 1, then set a limit that is not just the largest healthy score."
---

## Where I stopped

- **Understood:** how the fingerprint is built and how the paper counts a mismatch. My first count was defined differently from the paper's, and it is now fixed.
- **Still investigating:** a better limit than the largest healthy score, and the same check through a real KV store.

## What to do

**Question.** Is there a check that stays the same across healthy machines and changes clearly when the KV is wrong: wrong prompt, wrong model version or wrong precision?

**Why it matters.** Two healthy machines can write different words for the same prompt, so comparing the words cannot say whether a reused KV was the right one. A KV store can hand out a wrong KV while every log looks clean.

**What the paper showed.** The paper keeps the 128 largest values of the last layer at every 32nd output token. A checker recomputes them in one pass and counts how many disagree. The paper tested NVIDIA GPUs only, and it says it did not test KV cache compression.

**What is new here.** Using the fingerprint to catch a wrong cache, and checking that it holds on AMD.

**Needs.** 2 different GPU types.

**Needs first.** How far do outputs drift when nothing is wrong?

## Material

- [TOPLOC: A Locality Sensitive Hashing Scheme for Trustless Verifiable Inference](https://arxiv.org/abs/2501.16007) (arXiv 2501.16007)
- [Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference](https://arxiv.org/abs/2506.09501) (arXiv 2506.09501)
- [CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion](https://arxiv.org/abs/2405.16444) (arXiv 2405.16444)

## Attempts

### Attempt 1: three checks side by side

**Tried:** One script scores three checks on the same healthy runs and the same caches broken on purpose.

| Check | What it looks at |
| --- | --- |
| Words | Whether the output differs, and how far apart the probabilities are when both runs read the same text |
| KV | The difference between the KV that was used and a clean KV, worst layer |
| Fingerprint | The largest last-layer values at every Nth output token |

Caches broken on purpose: added noise, stored in 8-bit, one prompt token changed, positions shifted by one, two layers swapped, another prompt's cache, a cache made by another model version.

How the limit is set: healthy cases on half of the prompts give the normal limit. The other half is judged. Then the halves swap.

**Result:** Dry run on a laptop, then a run on one NVIDIA GPU with an 8B model in 16-bit. Numbers are not written here yet.

### Attempt 2: method check against the papers

**Tried:** Read the papers in full again and compared each part of the method with its source.

**Result:** The fingerprint settings match the paper. My count of mismatches did not match the paper's definition, so the script now reports the paper's count next to mine. Measuring a healthy range first and taking the limit from it is my own addition.

## Final solution

Not written yet.
