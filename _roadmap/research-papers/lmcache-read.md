---
title: "Read: LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference"
subject: research-papers
stage: "LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Continue the abstract: how LMCache cuts the KV transfer time, batching first, then pipelining."
---
## Paper

[LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference](https://arxiv.org/abs/2510.09665v2) · [PDF](https://arxiv.org/pdf/2510.09665v2) · [Code](https://github.com/LMCache/LMCache)

## Notes

Discussed on 26 November 2026. Reading progress: first pass, abstract only, not finished. These notes cover what was discussed, not the whole paper.

#### 1. What is the problem?

Before a model can answer, it has to process the input prompt. If the input is long, this step takes time and compute.

When another request comes in with the same long prompt, or the same beginning of a prompt, processing that part again is wasted work.

The model creates a KV cache while it processes the prompt. It is saved information about the tokens the model has already processed. The model can reuse it instead of calculating it again.

The problem is how to keep this information available for later requests when GPU memory is limited.

#### 2. If vLLM can already reuse KV cache, why do we need LMCache?

vLLM can reuse the KV cache of earlier requests, but only while that cache is still in GPU memory.

GPU memory is limited. When vLLM needs the space for other requests, it removes old, unused KV cache. This is called eviction. If a later request needs that cache and there is no other copy, vLLM has to calculate it again.

LMCache saves the KV cache outside GPU memory. When the same prompt, or a matching part of it, comes again, LMCache brings the saved cache back into GPU memory, so the model does not calculate it again.

```text
Without a saved copy outside the GPU:

Request A -> Process prompt -> KV cache in GPU
                                    |
                              Cache removed
                                    |
Request B -> Process the same prompt again

With LMCache:

Request A -> Process prompt -> KV cache in GPU
                                    |
                          Save a copy elsewhere
                                    |
Request B -> Load saved KV cache -> Reuse it
```

If vLLM alone meets the need, LMCache is not needed.

One correction to keep in mind: the discussion started from vLLM's prefix caching on the GPU. That does not mean vLLM cannot use CPU memory. The paper also says inference engines have built-in GPU-to-CPU KV cache transfer. The wider purpose of LMCache is to make storing, fetching and sharing KV cache efficient across storage locations and across inference instances.

#### 3. Where can LMCache store KV cache?

| Location | Simple meaning |
| --- | --- |
| GPU memory | Memory on the GPU, where the model uses the KV cache |
| CPU memory (RAM) | Memory on the server. Slower to reach from the GPU, but often larger |
| Storage (SSD or hard disk) | Where data is saved for later. Slower than RAM, but usually has more space |

The paper also describes remote storage. That part has not been discussed yet.

Moving KV cache out of GPU memory is called offloading. The benefit is not that storage is faster than GPU memory. The benefit is that fetching a saved copy can be faster than calculating the same KV cache again.

#### 4. Sharing KV cache between vLLM instances

LMCache does not only help one vLLM instance reuse its own earlier work. It can also let different instances share KV cache.

Take two vLLM instances, A and B, serving the same model:

1. Instance A receives a long prompt.
2. Instance A processes the prompt and makes its KV cache.
3. LMCache saves the KV cache in a place that instance B can reach.
4. Later, instance B receives the same prompt.
5. Instance B fetches the saved KV cache and does not calculate the matching part again.

```text
Request 1
    |
    v
vLLM Instance A
    |
    |  Saves KV cache
    v
Shared LMCache storage
    |
    |  Retrieves KV cache
    v
vLLM Instance B  <-  Request 2 with the same prompt
    |
    v
Response
```

#### 5. Prefill and decode (PD) disaggregation

Normally one vLLM instance handles the whole request in two stages:

- **Prefill:** read and process the input prompt. This produces the KV cache.
- **Decode:** use the KV cache to write the answer, token by token.

With PD disaggregation, the two stages run on different vLLM instances. One instance processes the prompt. Another instance writes the answer for the same request. LMCache carries the KV cache from the first instance to the second.

```text
Normal setup                         PD-disaggregated setup

User request                         User request
    |                                    |
    v                                    v
One vLLM instance                    vLLM Instance A (Prefill)
    |                                    |
    +-- Prefill: process the prompt      |  Generates KV cache
    |                                    v
    +-- Decode: generate the answer  LMCache
    |                                    |
    v                                    |  Transfers KV cache
Response                                 v
                                     vLLM Instance B (Decode)
                                         |
                                         v
                                     Response
```

How this differs from section 4: there, A and B serve two different requests that share a prompt. In PD disaggregation, A and B work together on one request.

#### 6. How does LMCache move the KV cache?

This is the first technical contribution in the abstract: making KV cache transfers faster.

Take two vLLM instances on two GPUs in the same machine. Instance A processes the prompt and makes the KV cache in the first GPU's memory. LMCache can copy the cache into CPU RAM, and then from RAM into the second GPU's memory. Instance B then uses it to write the answer.

```text
GPU 1 - vLLM Instance A (Prefill)
    |
    |  Copy KV cache out
    v
CPU RAM
    |
    |  Copy KV cache back into GPU memory
    v
GPU 2 - vLLM Instance B (Decode)
```

This is one possible route, not the only one. The exact path depends on the setup.

The problem is that moving the cache takes time. If the move is too slow, it removes the benefit of not recomputing.

LMCache tries to cut this time. The abstract mentions grouping transfers together (batching) and letting data movement and computation overlap (pipelining). These two ideas were only introduced. How they work has not been studied yet.

#### 7. The core idea so far

LMCache is an extra layer that helps vLLM and other inference engines save, fetch and share KV cache.

Its two main uses discussed so far:

1. Save KV cache outside GPU memory so later requests can reuse it.
2. Move KV cache between inference instances, including when one instance does prefill and another does decode.

#### Where I stopped

Still on the first pass, in the abstract. Next: how LMCache cuts the transfer time, batching first, then pipelining. After that, the other contributions and the results in the abstract.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- My rule for exercises: save one only when I say "make this an exercise", keep the context, the problem and the implementation task, and build it after finishing the paper.
