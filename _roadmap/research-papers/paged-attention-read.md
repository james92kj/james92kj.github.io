---
title: "Read: Efficient Memory Management for Large Language Model Serving with PagedAttention"
subject: research-papers
stage: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Read the evaluation."
---
## Paper

[Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) · [PDF](https://arxiv.org/pdf/2309.06180)

## Notes

Discussed on 25 November 2026. The core idea is covered: fixed-size blocks, the block table and sharing prompt blocks. The evaluation is left for later. These notes cover what was discussed, not the whole paper.

#### 1. What to look for on a first pass

On a first pass through a systems paper, answer three questions in plain words: what problem did the authors see, what did they change, and how did they check that it helped.

| Section | What to take away |
| --- | --- |
| Abstract | The problem, the idea and the main result the authors claim |
| Introduction | Finish this sentence: "The system struggles when ___ because ___." |
| Related work | The closest earlier approach, and one difference the authors say matters |
| Method | Follow one small example. Ask what the system does differently when a request arrives or writes its next token |
| Evaluation | The baseline (what it is compared with), the workload (the requests it ran) and the metric (what was measured) |
| Conclusion | The main takeaway in one sentence. Mark any claim to check on the second pass |

Example of a claim to check: if the abstract says a server "handles twice as many requests per second", ask in the evaluation whether it does so while users wait about the same time.

#### 2. The title, and what serving means

The title is "Efficient Memory Management for Large Language Model Serving with PagedAttention". Keep "language model serving" together.

Serving means responding to a user's request.

#### 3. The problem

- A request grows token by token, so the memory it needs keeps changing. It is token by token, not word by word. A token can be smaller or bigger than a word.
- The system knows how long the prompt is. It does not know how long the answer will be. So it has to manage memory without knowing the ending.
- For each token it processes, the model computes that token's keys and values and saves them, so it can look back when it predicts the next token. This is a normal part of writing the answer.
- The growing collection of saved keys and values is the KV cache.
- The KV cache lives in GPU memory (HBM, the GPU's high-bandwidth memory). The compute cores read it from there when they do attention. As the KV cache grows, it takes more space in HBM.

The question the paper answers: how do we use GPU memory efficiently as the KV cache grows?

#### 4. The idea: fixed-size blocks, given as the request grows

vLLM does not set aside one big space in HBM for a request at the start. It gives each request fixed-size blocks as it processes more tokens. A block is a small, fixed chunk of GPU memory. It adds a new block only when the current ones are full.

Worked example, with made-up numbers. A request ends after 5 tokens. One slot holds the keys and values of one token.

| | A made-up engine that reserves up front | vLLM, with 4 slots per block |
| --- | --- | --- |
| Space given to the request | 16 slots at the start | 2 blocks, 8 slots, given as tokens arrive |
| Slots used | 5 | 5: four in the first block, one in the second |
| Slots left unused | 11 | 3, inside the second block |
| Free for other requests | Nothing | The other 2 blocks |

16 slots with 4 slots per block is 4 blocks. Say "slots" for token places and "blocks" for groups of slots. Mixing the two words was the source of confusion.

This is what the paper means by less wasted memory, and why more requests fit on the same GPU.

#### 5. The block table

- The blocks of one request do not have to sit next to each other in HBM. They can be next to each other or far apart. The word for "next to each other in memory" is contiguous.
- vLLM is the software. HBM is the memory where the blocks sit. vLLM records the location of each block in a block table.
- Each request has its own block table. The table has one entry per block. If the first entry says 7, the first block of that request is stored in GPU memory block 7.
- The table gets longer only when the answer keeps growing. Nothing is set aside for tokens that may never be written.

#### 6. How a token's keys and values are found

To read the keys and values of token 5 in the example:

1. Read the second entry in the request's block table. It says where the second block is in HBM.
2. Go to that block in HBM.
3. Read the first slot in that block. Token 5 sits there, because the first block holds tokens 1 to 4.

The lookup starts in the block table, not in HBM.

#### 7. Sharing prompt blocks

One request sends one prompt and asks for two answers. Both answers start from the same prompt. vLLM stores the keys and values of the prompt once, in one block in HBM. Each answer has its own block table, and both tables point to that same block. There is one copy in memory, not two.

#### How I say it

"Serving means responding to a user's request. For each token, the model computes keys and values and stores them in HBM. As more tokens are processed, they pile up. That growing collection is the KV cache. vLLM does not reserve one big space at the start. It gives each request fixed-size blocks as it processes more tokens, and records the location of each block in a block table."

#### Where I stopped

The core ideas are done: fixed-size blocks, the block table lookup, and sharing prompt blocks. Still to read: the evaluation.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- No exercise was saved in this discussion.
