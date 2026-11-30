---
title: "Read: Fast Transformer Decoding: One Write-Head is All You Need"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Read sections 4.2 (quality), 4.3 (speed) and 5 (conclusion), then start the exercises."
---
## Paper

[Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) · [PDF](https://arxiv.org/pdf/1911.02150)

## Notes

Discussed on 24 November 2026. Covered: the abstract, the introduction, the background on attention, the idea of multi-query attention and the start of the performance analysis. The experiments (quality, speed) and the conclusion were not read in the discussion. They were turned into exercises. These notes cover what was discussed, not the whole paper.

#### 1. The paper in one paragraph

"Fast Transformer Decoding: One Write-Head Is All You Need", by Noam Shazeer, 2019.

The author wants the model to finish writing its answer faster, without hurting quality much. When the model writes new text, it goes one token at a time and keeps looking back at what it already wrote. Looking back means pulling stored notes out of memory, and that is slow. The change is to let the heads in one layer share one set of notes, where before each head kept its own. There is less to pull in, so it runs faster, and the output is usually almost as good.

Decoding means generating the output one token at a time.

#### 2. Query, key and value

| Term | Plain meaning |
| --- | --- |
| Query | What am I looking for right now? |
| Key | What can I compare my query against, to judge whether this item is relevant? |
| Value | What information does this item add, if it matches? |

Attention compares the query with the keys and gives each item a level of importance. It then mixes the values by those levels. A stronger match between query and key gives that value more say in the result. The paper calls this a weighted sum.

#### 3. Why generating text is slow

- During training, the model can process many token positions together.
- During generation, it writes tokens one after another, because each new token depends on what was written before.
- At every step, attention reads the stored keys and values of the earlier tokens. These are the "notes", and together they are the KV cache.
- In the original multi-head attention, each head has its own keys and values. So there are many notes to pick up at every step.
- The slowdown is not that the math is huge. It is the constant traffic of moving that data out of memory. The paper calls this limit memory bandwidth: how fast the hardware can move data from memory to where it is used.

#### 4. The change: multi-query attention (MQA)

- Each head keeps its own query.
- All heads in the same layer share one set of keys and values.
- Each layer still keeps its own keys and values. The sharing is inside a layer, not between layers.
- The name: many queries (one per head), all using one shared set of notes.

In a layer with 8 heads, the original attention keeps 8 separate key and value sets for every earlier token. Multi-query attention keeps one.

The name is multi-query attention. Grouped-query attention is a different, later idea.

#### 5. If the heads share keys and values, how can they differ?

Each head asks a different question. Take two earlier tokens, "cat" and "mat". All heads in the layer look at the same saved notes for the two tokens. One head's query may match "cat" strongly, so it gives "cat" most of its attention. Another head's query may do the opposite. The notes are the same, the mix is different, so the outputs can differ.

One correction: different queries can give different outputs, but they do not have to differ every time.

#### 6. What sharing does and does not change

- The model still computes keys and values for every new token.
- Both versions still read the stored keys and values during generation. The difference is how much they read, not whether they read.
- The keys and values are stored in GPU memory (HBM), not in a small on-chip cache.
- For a full sequence, the attention matrix is still n by n per head. Sharing does not remove that.
- The paper is about speed, not about better quality. It accepts a small drop in quality.
- A smaller KV cache does not by itself mean an equally large speed-up. The speed has to be measured.

The example of 80 MB going down to 10 MB was made up to show the one-eighth idea. It is not a number from the paper. The pen-and-paper version with stated assumptions is Exercise 5.

#### 7. How the paper is laid out

| Part | What it does |
| --- | --- |
| Abstract | States the change and the speed claim. It gives no exact numbers |
| 1. Introduction | Says decoding is limited by memory reads, and offers MQA as the fix |
| 2. Background | Reviews attention and multi-head attention |
| 3. Multi-query attention, with performance analysis | Defines the sharing and works out the cost |
| 4.1 Experimental setup | English to German translation first |
| 4.2 Model quality, 4.3 Speed | Not read yet |
| 5. Conclusion | Not read yet |

The introduction follows a pattern worth noticing when rereading: what exists, what problem remains, what causes it, and what the author changes.

A reading habit from this session: treat a result in the abstract as a claim to check against the experiments. For "our approach makes generation faster", ask: faster than which method, on what hardware, batch size and sequence length, and with what effect on quality?

#### How I say it

"In multi-query attention, each head in a layer keeps its own queries, and all heads in that layer share one set of keys and values. The keys and values are stored in HBM and read from HBM. Sharing reduces how much KV data is stored and read. Reading less KV data can speed up generation, with a small quality cost."

Say "can", because the speed-up is not guaranteed. Say "core idea", not "thought process".

#### Where I stopped

Stopped at section 4.1. The rest was turned into the 20 exercises listed below, with the answers left for later.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- The 20 exercises come from my saved workbook for this paper. Their wording is kept as it was written.
- The paper has three result tables and six pseudocode blocks, and no figures. The drawing exercises ask me to draw the design myself.
- No experiments have been run for the workbook yet.
