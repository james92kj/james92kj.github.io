---
title: "Read: Efficiently Modeling Long Sequences with Structured State Spaces"
subject: research-papers
stage: "Efficiently Modeling Long Sequences with Structured State Spaces"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Work a state update with a vector using real numbers, then map it to the paper's notation. Then the related work."
---
## Paper

[Efficiently Modeling Long Sequences with Structured State Spaces](https://arxiv.org/abs/2111.00396) · [PDF](https://arxiv.org/pdf/2111.00396)

## Notes

Discussed on 5 November 2026. Covered: why the paper exists, what a state and an update rule are (with small number examples), the abstract, a short summary of the introduction and two reported results. The method and the evaluation have not been read. These notes cover what was discussed, not the whole paper.

#### 1. Why this paper exists

The paper is "Efficiently Modeling Long Sequences with Structured State Spaces". The model is called S4.

- A sequence is a list of inputs in order: tokens in a text, samples in audio.
- A step is one position in the sequence. For text with one token per position, 10,000 steps is 10,000 tokens.
- "Long" has no strict cutoff. This paper talks about 10,000 steps or more.
- Transformers also handle long sequences. The issue is cost. With full attention, each token looks back at the earlier tokens, so the work grows as n squared. Double the length and the attention work goes up about four times.
- S4 looks for a cheaper way to carry information across a long sequence.

The "4" in S4 is not a version number. S4 stands for Structured State Space Sequence model, which has four S's. There is no S1, S2 or S3 to read first.

#### 2. State and update rule

A state space model reads a sequence one input at a time. It keeps a state and updates it with each new input.

- The state is the set of stored numbers. "Memory" and "state" mean the same thing here.
- The update rule says how the state changes when a new input arrives.
- "State space" means all the values the state could take.
- For text, a token is first turned into numbers, the same as in a Transformer. The model then mixes those numbers with its current state to get the new state.

#### 3. Example: the rule decides what the state keeps

Rule A: new state = old state + new input. The state starts at 0.

| Inputs | State after each input |
| --- | --- |
| 2, then 3 | 2, then 5 |
| 3, then 2 | 3, then 5 |

Both orders end at 5. The state has the total, but the order is lost.

Rule B: new state = half of the old state + new input. The state starts at 0 for each run.

| Inputs | State after each input |
| --- | --- |
| 2, then 3 | 2, then 4 (half of 2 is 1, plus 3) |
| 3, then 2 | 3, then 3.5 (half of 3 is 1.5, plus 2) |

Same numbers, different order, different final state. So having a memory is not enough. How the memory is updated decides what information it keeps.

With rule B, an earlier input still counts, but less at every step. This is decay.

#### 4. A state with more than one number

S4's state is a group of numbers (a vector), not one number. "Fixed-size state" means the number of entries stays the same. Their values keep changing.

Example with two numbers. The first keeps half of its old value at each step. The second keeps three quarters (multiply by 0.75). Both start at 0.

| Input | First number | Second number |
| --- | --- | --- |
| 2 | 2 | 2 |
| 3 | 4 (half of 2 is 1, plus 3) | 4.5 (three quarters of 2 is 1.5, plus 3) |

The first number fades faster and the second fades slower. They are two summaries of the same history.

Three quarters is not one third. I mixed these up once.

#### 5. S4 next to a Transformer

| | Transformer with full attention | S4 |
| --- | --- | --- |
| How it uses earlier tokens | Each token looks back at the earlier tokens | It carries a fixed-size state that summarises all earlier tokens |
| How the work grows with n inputs | About n squared | About n, for a fixed model size |

Three cautions from the discussion:

- The state is a compressed summary. It is not guaranteed to keep exactly the same information as attention.
- Compression does not automatically mean worse quality. Only experiments can tell.
- Real speed depends on the implementation and the hardware, not only on how the work grows.

The toy rule halves an earlier input at every step, so it fades quickly. S4 uses a more careful update, so information can last across longer sequences. Not perfectly, but better. How it does that is in the method, which has not been read yet.

#### 6. The abstract, sentence by sentence

1. **The goal.** One model, built on clear principles, that works for many kinds of sequence data and tasks, especially when information from far back still matters. Modalities are types of data, such as text or audio. Long-range dependencies means something from far back still matters later. This sentence is a goal, not a result.
2. **The gap.** RNNs, CNNs and Transformers have special variants for long dependencies. They still struggle to scale to very long sequences of 10,000 or more steps.
3. **Earlier state space models.** With the right choice of a matrix called A, these models can hold long-range information. A matrix is a table of numbers. A controls how the existing state carries forward. It plays the part of "multiply by half" in the toy rule, but for several numbers at once. The details of A are parked until the paper explains the earlier work.
4. **The cost of the earlier approach.** It used too much compute and memory.
5. **S4.** A structured way to set up the model so that it runs much more efficiently and keeps the theoretical strengths. This is the authors' claim, to be checked against the method and the experiments.
6. **The technique.** They adjust the matrix A in a careful way, so the maths can be reorganised into a form that is cheaper to compute. How this works is left for the method section.
7. **The results.** Strong image classification, faster generation in their tested setting, and strong results on long-sequence benchmarks.

A sentence that lists speech, genomics, internet traffic and forecasting as uses was first quoted as part of the abstract. That was a mistake. It is not in the abstract.

A reading habit from this session: a claim is what the authors say. Evidence is what they show to support it. The abstract says what they report. The evaluation shows the tests, so the claim can be judged there.

#### 7. The introduction in short

S4 is a building block for neural networks that process long sequences. The aim is to use information from far back without a large growth in computation. Earlier state space models could keep long context but were costly. S4 reorganises that maths to cut the computation and memory needed. The authors then test speed and quality on several tasks.

#### 8. Two reported results

These are the paper's numbers, as read out in the discussion. I have not checked them against the tables myself.

| Task | What the paper reports |
| --- | --- |
| Image classification on sequential CIFAR-10 | 91.13% accuracy |
| Text generation on WikiText-103, speed | 48,000 tokens per second for S4 against 800 for their Transformer baseline. About 60 times faster in their setup |
| Text generation on WikiText-103, quality | Perplexity 20.95 for S4 against 20.51 for the Transformer. Lower is better, so S4 is slightly worse |

So in that experiment, generation is much faster and quality is close but a little lower.

#### 9. Exercises saved during the discussion

1. Count the query-key comparisons of full attention for a few sequence lengths. This is Exercise 1 below.
2. Study the main kinds of attention one by one. For each: explain the problem it addresses, trace a small number example, implement it in PyTorch, and state what changed against standard attention and what trade-off it brings. This is Exercise 2 below. The study order noted was: scaled dot-product attention, self and cross attention, bidirectional and causal attention, multi-head attention, multi-query and grouped-query attention, multi-head latent attention, local and sparse attention, dynamic sparse attention, linear attention and Performer, gated recurrent attention, and FlashAttention.
3. Look at how sequence models are used in speech, genomics, internet traffic and forecasting. For each: what is in the sequence, what is predicted, and why earlier information matters. This is Exercise 4 below.

#### How I read with this paper

Three passes. Pass 1 builds a rough map of the paper: what each section is for and what the authors claim. Detailed mechanisms and equations wait for later passes. One small idea at a time, with a number example before the paper's symbols.

#### Where I stopped

First pass. The abstract is done and the introduction was only summarised. Next: a state update with a vector, worked with real numbers, then the same calculation in the paper's notation. After that the related work, where the matrix A and the earlier state space models are explained.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- Four exercises were noted during the reading. They are the last steps in this section.
