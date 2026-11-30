---
title: "Read: XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models"
subject: research-papers
stage: "XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Pass 2, introduction: what traditional engines do inefficiently that XGrammar improves. Then section 2, the background."
---
## Paper

[XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models](https://arxiv.org/abs/2411.15100) · [PDF](https://arxiv.org/pdf/2411.15100)

## Notes

Discussed on 19 and 20 September 2026, with a short follow-up on 25 October 2026. This was the first paper I read with the three-pass method. Covered: what each section of a paper is for, the abstract sentence by sentence, a skim of the headings, figures and tables, the introduction, and a worked example of why some tokens need the parser's stack. The background, the method and the evaluation have not been read in detail. These notes cover what was discussed, not the whole paper.

#### 1. What each section of a paper is for

| Section | The question to read it with |
| --- | --- |
| Abstract | What is the whole paper claiming? Pull out: problem, existing difficulty, key idea, result, contribution |
| Introduction | Why should I care? What is slow today, and why is the obvious way not good enough? |
| Background | Which ideas will the authors rely on later without explaining them again? |
| Method | What did they actually build? For each optimisation: what was expensive before, what did they notice, what work is now avoided |
| Evaluation | Did they prove their claims? Look at baselines, workloads, hardware, metrics and ablations |
| Related work | What existed before? This is how the authors place their own work. It is not proof that the placement is right |
| Conclusion | What do the authors want me to remember? If my understanding is very different, go back |

A paper is an argument, not a textbook. The introduction sets up the problem, the method explains the answer, and the evaluation tries to show that the answer works.

Pass 1 is for a map of the paper, not for full understanding. Do not stop at every unknown term on pass 1.

#### 2. The abstract, sentence by sentence

| Sentence | Its job | Plain meaning |
| --- | --- | --- |
| 1 and 2 | Motivation | Agents need output that a program can parse: code, function calls, commands. So structured generation matters during inference. This is not about training the model to be better at JSON |
| 3 | Existing approach | A context-free grammar (CFG) is a set of rules for what valid output looks like. Constrained decoding stops the model from sampling a token that breaks the rules |
| 4 | The bottleneck | Running the grammar means going through several stack states over every token in the vocabulary, at run time. That adds overhead |
| 5 | The proposal | XGrammar, an engine for structured generation |
| 6 | The key idea | Split the vocabulary. Context-independent tokens can be checked ahead of time. Context-dependent tokens must be checked at run time |
| 7 | Extra optimisation | Context expansion: transform the grammar so fewer tokens need a run-time check |
| 8 | Extra optimisation | A persistent stack makes the remaining run-time checks cheaper |
| 9 | System design | The grammar work on the CPU overlaps with the model's work on the GPU |
| 10 and 11 | Results | Up to 100 times faster than existing solutions, and near-zero overhead inside a serving engine |

Words such as "however" often mark the place where a paper states the problem it exists to solve. "In this paper, we propose" marks the thing being introduced.

One thing noticed in sentence 7: the abstract says context expansion reduces the number of context-independent tokens. Section 3.2 says it reduces the context-dependent ones, from 1,134 to 120. The method section is the one to trust. Lesson: do not assume every sentence in a published paper is worded correctly. Check important claims against the method and the experiments.

Questions to ask of "up to 100 times" and "near-zero overhead": compared with what, on which grammar, which model, which CPU and GPU, which batch size, which metric, and average or tail?

#### 3. Where the grammar sits in the decode loop

1. The model runs and gives a score (logit) for every token in the vocabulary.
2. The grammar engine works out which tokens are allowed right now and builds a token mask.
3. The scores of the tokens that are not allowed are set to minus infinity. After softmax their probability is zero.
4. The sampler picks the next token from what is left.

XGrammar does not change the model's forward pass. It works on step 2: making the mask.

#### 4. How the paper is laid out

| Section | What it holds |
| --- | --- |
| 1 | Introduction |
| 2 | Background: constrained generation, context-free grammars and pushdown automata (PDA) |
| 3.1 | Adaptive token mask cache. The paper calls this its key optimisation |
| 3.2 | Context expansion |
| 3.3 | Persistent execution stack |
| 3.4 | Optimisations of the pushdown automaton structure |
| 3.5 | Overlapping mask generation with LLM inference |
| 4 | Evaluation: mask generation speed, end-to-end serving, ablation, effect on structured tasks |
| 5 and 6 | Related work, conclusion |

What the figures show, from the skim:

- **Figure 1.** The whole system in one picture. The previous output is parsed by a pushdown automaton. The top of its stack is used to fetch a mask that is mostly computed ahead of time. The few context-dependent tokens are checked at run time. The two are merged into the final mask.
- **Figure 2.** The decode loop in section 3 above.
- **Figure 3.** A small recursive grammar. An array can hold strings and other arrays. Because of this the parser must remember where it came from, and it uses a stack for that.
- **Figure 4.** Three groups of tokens: context-independent and accepted, context-independent and rejected, and context-dependent, which need a run-time check.
- **Figure 5.** Adaptive storage. If a grammar position accepts almost every token, store only the rejected ones. If it accepts very few, store only the accepted ones.
- **Figure 6.** Context expansion. More grammar context is looked at during preprocessing, so some tokens that looked context-dependent can be rejected ahead of time.
- **Figure 7.** The persistent stack. Several stacks share their common part in a tree and are not stored as separate copies. This helps with branching and with going back to an earlier state. Tokens such as "read", "ready" and "reader" share the prefix "read", so that part is not parsed again and again.
- **Figure 8.** The mask is made on the CPU while the GPU runs the model. The two meet just before sampling. During prefill, the CPU can prepare the grammar.
- **Figures 9 and 10.** Figure 9 measures mask generation alone, against Outlines, llama.cpp grammar and lm-format-enforcer. Figure 10 measures time per output token inside a real serving engine.

A component that is 100 times faster does not make the whole serving stack 100 times faster. That is why the paper has both a component benchmark and an end-to-end benchmark.

#### 5. Reported numbers to check on the second pass

These are the paper's numbers as read in the discussion. I have not checked them against the tables myself.

| Where | What the paper reports |
| --- | --- |
| Section 3.1 | Llama-3.1 with the JSON grammar: 1,134 of about 128,000 tokens are context-dependent |
| Section 3.2 | Context expansion brings 1,134 down to 120, about 90% fewer |
| Figure 5 | Mask cache storage goes from 160 MB to 0.46 MB for Llama-3.1 with the JSON grammar |
| Table 2 | Time per output token at batch size 1: 6.2 ms to 6.3 ms with JSON Schema, 6.3 ms to 6.3 ms with the JSON grammar |
| Table 4 | Outputs with correct syntax: 62% to 100% for function calling, 80% to 100% for XML |
| Introduction | Up to 100 times lower per-token grammar latency, and up to 80 times faster end-to-end structured serving, on Llama-3.1 and an H100 |

Table 3 is the ablation. It shows the time to make one mask as each optimisation is added:

| Version | Time per mask |
| --- | --- |
| Pushdown automaton baseline | 65.776 ms |
| + node merging | 38.280 ms |
| + adaptive token mask cache | 0.154 ms |
| + rule inlining | 0.035 ms |
| + context expansion | 0.018 ms |

The biggest drop comes from the adaptive token mask cache. This matches the paper calling it the key optimisation, and it tells me where to spend attention in section 3.

Correct syntax is not the same as a correct answer. A grammar can make sure that `{"temperature": 9000}` is valid JSON. It cannot make sure that 9000 is the right value.

#### 6. The introduction as an argument

1. Agents need output that software can consume, so a malformed output breaks the link between the model and the program.
2. Constrained decoding enforces the structure: at every step, only tokens that fit the structure are allowed.
3. A context-free grammar is used to describe the structure because it is flexible. Its rules can refer to other rules, also to themselves. This covers JSON, SQL and custom formats.
4. That makes it expensive, for three reasons:
   - The vocabulary is large, about 128,000 tokens for Llama 3.1, and the check runs at every decode step.
   - The grammar is recursive, so the parser carries a stack. The stack has no fixed depth, so there are too many possible full stacks to compute a mask for each one ahead of time.
   - One LLM token can hold several characters and can cross from one part of the grammar into another.
5. The insight: most tokens can be judged from the current grammar position alone. Only a small group needs the full stack.
6. The design: compute the easy group ahead of time and keep the results in the adaptive token mask cache, looked up by the top of the stack. Check the small group at run time.

The three contributions the authors list are the adaptive token mask cache, the persistent execution stack, and the co-design of the grammar engine with the serving engine. Context expansion is not listed as a contribution on its own.

The design works at four levels:

| Level | What does it |
| --- | --- |
| Avoid the work | Compute context-independent tokens ahead of time |
| Reduce what is left | Context expansion |
| Make the rest cheaper | Persistent stack and automaton optimisations |
| Hide the remaining time | Overlap the CPU grammar work with the GPU model work |

A way to mark up any introduction: motivation, existing approach, bottleneck, insight, design, results, contributions.

#### 7. Worked example: what the grammar engine does at each step

The first reading of the introduction did not give me a clear picture. So we stopped and built one small example, one statement at a time.

The target output is `{"name":"James"}`. The vocabulary is made up and has only 8 tokens:

| Token | Allowed as the first token? | Allowed after `{` ? |
| --- | --- | --- |
| `{` | Yes | No |
| `}` | No | Yes |
| `"` | No | Yes |
| `:` | No | No |
| `name` | No | No |
| `James` | No | No |
| `hello` | No | No |
| `123` | No | No |

At the start, the model may give `hello` the highest score. The grammar says the output must start with `{`, so every other token is masked and `hello` cannot be picked. After `{` is produced, the model runs again, and the grammar engine checks all 8 tokens again and builds a new mask.

With a real vocabulary this is about 128,000 checks, and it happens at every output token. That is the basic cost.

#### 8. Why the parser needs a stack

Arrays can hold arrays, and objects can hold arrays, so structures are nested. For this output:

```
[ { "name": "James" } ]
```

while the parser is on "James", it has to remember: array, then object, then string (the current one). When the string ends it goes back to the object. When the object ends it goes back to the array.

The stack remembers the nested grammar structures we came through, so when the current structure finishes, the parser knows where to return.

"The structure a string is inside" means its parent. In `["James"]` the string is an element of an array. In `{"name": "James"}` the string is inside an object.

#### 9. Why one token can need the stack

A grammar works on characters. An LLM produces tokens, and one token can hold several characters.

Say the output so far is `["Jam` and the parser is inside a string.

| Candidate token | What happens, character by character | What the check needs |
| --- | --- | --- |
| `es` | e and s both stay inside the string | Only the current position |
| `"` | It ends the string, and the token ends there too | Nothing after the string has to be checked |
| `es"]` | e and s stay inside the string. The quote ends the string. Then `]` still has to be checked | What the string was inside |

For the last one: if the string was inside an array, `]` can be valid. If it was inside an object, as in `{"name":"James"`, then `]` is not valid there.

This does not mean checking the whole generated text again. Only the rest of the token has to be checked, and for that the parser looks at the parent stored on the stack.

So there are two kinds of candidate tokens:

- A token that stays inside the current structure, such as `hello` inside a string. The current grammar position is enough. The paper calls this a **context-independent** token.
- A token that finishes the current structure and keeps going, such as `"]`. The parent on the stack is needed. The paper calls this a **context-dependent** token.

The naive way runs the grammar for all 128,000 tokens at every step. XGrammar's observation is that most tokens are of the first kind, so their result can be computed ahead of time, and only the small second group needs the full stack at run time.

This also answers one of the pass 2 questions: why not compute a mask ahead of time for every grammar state? Because the full state includes the whole stack, and the stack can grow without a fixed limit. There are too many possible full stacks.

#### 10. The XGrammar workflow page (25 October)

A short separate session on the "Workflow of XGrammar" page in the library's documentation, version 0.2.8.

The page has two stages. First prepare the grammar. Then apply it while the model generates.

| Stage | Component | Its job |
| --- | --- | --- |
| Prepare | Grammar | Defines the allowed output structure: JSON, a regular expression or custom rules |
| Prepare | TokenizerInfo | Gives the model's vocabulary, so rules can be checked against real tokens |
| Prepare | GrammarCompiler | Preprocesses the grammar and prepares what makes masking fast. Also covers compile threads and caching |
| Prepare | CompiledGrammar | Holds the prepared grammar, the tokenizer information and the token mask cache |
| Generate | Token bitmask | Records compactly which tokens are allowed right now |
| Generate | GrammarMatcher | Tracks progress through the structure and produces the next mask |
| Generate | Generation loop | Compute logits, apply the mask, pick a token, update the matcher, repeat until the end |

The central idea: prepare the rules first, then update the allowed tokens as generation moves on. The mask is applied before the next token is picked.

Step 1 was "what is a grammar": a set of rules that says which outputs are allowed. The example grammar: the output must be a JSON object with exactly one field named "answer", and its value must be "yes" or "no". The check left open for me: does `{"answer": "maybe"}` follow these rules, and why?

#### How I read with this paper

Three passes. Pass 1 gives a map: sections, headings, figures and claims. Pass 2 goes section by section and rebuilds the authors' argument. Pass 3 is being able to explain the whole mechanism myself.

What worked on 20 September: one statement, one example, my acknowledgement, and only then the next statement. A long explanation with many new terms at once did not work.

#### Where I stopped

Pass 2, in the introduction. The difference between context-independent and context-dependent tokens is clear. The next question was: traditional engines have the same stack, so what exactly were they doing inefficiently that XGrammar improves? After that, section 2, the background: constrained decoding, context-free grammars, pushdown automata and the stack, using one small grammar throughout.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- The first 7 questions were asked while reading. The other 11 come from my reading plan and have not been covered yet.
- No saved exercises for this paper.
