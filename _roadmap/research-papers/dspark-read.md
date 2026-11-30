---
title: "Read: DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation"
subject: research-papers
stage: "DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Finish the introduction: the result under strict latency limits and the open-source contributions. Then section 2."
---
## Paper

[DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation](https://arxiv.org/abs/2607.05147) · [PDF](https://arxiv.org/pdf/2607.05147)

## Notes

Discussed from 13 to 19 October 2026. Covered: why this paper was picked, the abstract (the first six sentences in detail), how DSpark differs from EAGLE-3 and DFlash, and almost all of the introduction. Section 2 onward has not been read. These notes cover what was discussed, not the whole paper.

#### 1. Why this paper

DSpark was picked as the next read after H-Spec. H-Spec takes its Markov head from DSpark, so reading DSpark explains a part already met in H-Spec. DSpark also adds a second idea that H-Spec does not have: deciding how much draft work is worth checking when the server is busy.

#### 2. Speculative decoding in one line

One part guesses and another part checks. A small draft model (the drafter) proposes tokens, and the big model (the target) verifies them. The target has the final say on every token.

#### 3. The two problems the abstract names

- **Acceptance decay.** A parallel drafter proposes many tokens in one pass. The later guesses in the block do not depend closely enough on the guesses just before them, so they are accepted less often.
- **Verification waste.** Checking tokens that will probably be rejected uses up room in the target's batch. Under many requests at once, this lowers throughput.

#### 4. What DSpark does

| Part | Plain meaning |
| --- | --- |
| Semi-autoregressive generation | A parallel backbone produces scores for all draft positions in one pass. A small sequential part then walks through them so each guess pays attention to the one before |
| Confidence-scheduled verification | DSpark chooses, per request, how many draft tokens to send to the target. It uses the estimated chance that the draft prefix survives, and how the serving engine performs under load |

Example for the second part: four tokens are drafted. The first two look likely to be accepted and the last two do not. If the GPU is busy, only the first two are sent for checking.

#### 5. EAGLE-3, DFlash and DSpark

A "step" here means one pass through the draft model.

| | How it drafts | Does a guess depend on the token picked just before it? |
| --- | --- | --- |
| EAGLE-3 | One token per step. Four tokens need four steps, one after another | Yes, because it drafts in sequence |
| DFlash | All tokens in one pass. It takes the last confirmed token, adds mask tokens for the positions to fill, and predicts them all at once | Not directly. Attention learns which tokens tend to go together, but the second position does not know which first token was picked |
| DSpark | All positions in one parallel pass, then a small sequential correction | Yes, through the Markov head |

In all three, the target model verifies the drafted tokens in parallel. The sequential part of DSpark is inside the drafter, not in the verification.

The vLLM flag `--enforce-eager` has nothing to do with EAGLE. It is a debugging switch. EAGLE is a speculative decoding method.

#### 6. The Markov head

- It is a small component, not a full Markov model.
- The parallel backbone gives scores (logits) for all positions, not final tokens.
- The Markov head then goes through the positions in a small loop. The anchor token adjusts and picks token 1, token 1 adjusts and picks token 2, and so on.
- It is first order: each position depends on the token picked just before it, not on all earlier ones separately.
- The direction matters: token n adjusts the scores of token n+1, never the other way around.
- Example: if "New" was picked, the Markov head can raise "York" above "banana" for the next position. This can change which token is picked.
- It does not accept or reject tokens. Only the target model does that.
- "Causal dependency" here means the next token's prediction depends on the tokens before it. It does not mean cause and effect between words.

#### 7. How the verification length is chosen

The paper has a hardware-aware prefix scheduler.

- Offline, during engine initialisation, they measure how fast the engine runs at different batch sizes. This is stored as a throughput profile.
- Online, they look at how many requests are active and at the predicted acceptance chances, and pick the amount of verification that gives the best overall throughput.
- If checking 8 tokens would slow each step so much that overall throughput drops, the scheduler caps it at 4. The model can check 8. It is just not efficient for the whole system.

This part is not fully clear to me yet. It is the main question saved for the second pass (section 3.2.2 of the paper).

#### 8. Reported result, to check later

The abstract says that under live traffic in the DeepSeek-V4 serving system, DSpark gives 60 to 85 percent higher per-user generation speed at matched throughput, compared with the earlier production baseline. This is the authors' own measurement. A question to ask of it: how much of the gain comes from the drafter, and how much from the scheduling and backend changes?

A lesson to keep: measure drafting time, verification time, accepted tokens and concurrency together, not the acceptance rate alone.

#### 9. The introduction, paragraph by paragraph (14 October)

**Paragraph 1: the problem.** A language model writes text one token at a time. Each new token needs a full forward pass that depends on all tokens before it. So the time to answer grows with the length of the output. Speculative decoding is called a "principled" solution: it is based on sound reasoning, because it speeds things up without changing the target's output distribution.

**What happens when a draft token is rejected.** Say the draft is A B C D E.

1. The target runs on all five in one pass. Verification is in parallel.
2. Acceptance is decided in order, left to right. The target accepts A and B and rejects C.
3. A and B are kept. D and E are thrown away.
4. One replacement token is sampled for C. Call it X. Only one token is added, not several.
5. The output is now A B X, and a new speculative step starts from there.

The check is not a simple match. Each proposed token is accepted with a probability that keeps the final output in line with the target's distribution. "The longest prefix" means tokens are accepted in order until the first rejection.

How the replacement is sampled:

- The engine samples it, using the target model's probabilities.
- It looks at every possible token in the vocabulary, which the target and the drafter share.
- For each one, it takes the target's probability minus the drafter's probability. Example: the target gives a token 40% and the drafter gave it 25%, so the difference is 15 percentage points. That 15 is a weight, not the final chance of being picked.
- The replacement is sampled from the distribution built from these differences. It is sampled by probability. The most likely token is not simply taken.
- The drafter's probabilities are needed to cancel the drafter's bias. Without them the output would drift away from the target's distribution.

**Paragraph 2: two kinds of drafter.** There is a trade-off between how fast the draft is made and how many draft tokens the target accepts. A parallel drafter makes several tokens in one pass, so drafting time is lower, and longer blocks become practical, such as 10 tokens where 5 were used. But parallel drafters often have lower acceptance rates.

**Paragraph 3: two bottlenecks of parallel drafting.**

- Generation quality. The second token is not conditioned on the first token that was actually picked. The later a token appears in the draft block, the less likely it is to be accepted. Position 8 is less likely to be accepted than position 2. This is acceptance decay.
- System efficiency. The drafter proposes 10 tokens and only 3 are accepted. The target still had to verify all 10. With many requests at once, that wasted work lowers overall throughput. More draft tokens do not always mean higher throughput.

**Paragraph 4: what DSpark does about each.**

- For the missing link between tokens: semi-autoregressive generation. The parallel backbone predicts scores for all positions at once. These are scores, not final tokens. A lightweight sequential head then picks the first token and uses it to adjust the scores of the second. If the first token is "of", it raises "course" and lowers "problem" for the next position. The sequential head goes once across the draft positions. The backbone does not loop.
- For the wasted verification: confidence-scheduled verification. A confidence head, a linear layer plus a sigmoid, gives each draft token a probability. A value of 0.9 means a 90% chance that this token is accepted, given the ones before it were accepted. Only the promising tokens are sent for verification.

A correction I needed: the sequential head is what puts back the lost link between tokens. The confidence head is for efficiency. And it is the hardware-aware scheduler, not the confidence head itself, that uses those probabilities to decide how many tokens to verify.

**Paragraph 5: how it was tested.** Two settings. Offline benchmarks (maths, coding, chat) measure draft quality. Online deployment under real production traffic measures real efficiency.

| Setting | Target models | Compared against |
| --- | --- | --- |
| Offline | Qwen3-4B, 8B and 14B, and Gemma4-12B | EAGLE-3 and DFlash |
| Production | DeepSeek-V4-Flash and DeepSeek-V4-Pro | MTP-1, the baseline already in production |

**Offline results, as the paper reports them.** On the three Qwen3 models, across maths, coding and chat, DSpark raises the mean accepted length by about 30.9%, 26.7% and 30% over EAGLE-3, and by 16.3%, 18.4% and 18.3% over DFlash.

- Mean accepted length is the average number of tokens produced per speculative round, counting the bonus token.
- The bonus token comes from the target model. If the draft A B C is fully accepted, the target also gives D, so the round yields four tokens.
- A higher accepted length does not directly mean higher throughput. Drafting and verification costs also count.

**Production results, as the paper reports them.** Against MTP-1, at matched aggregate throughput:

| Model | Per-user generation speed |
| --- | --- |
| DeepSeek-V4-Flash | 60 to 85% higher |
| DeepSeek-V4-Pro | 57 to 78% higher |

"At matched aggregate throughput" means the system's overall token capacity is kept comparable. Each user gets tokens faster without the system serving less in total.

#### 10. MTP-1 and EAGLE-3

All of MTP-1, EAGLE-3, DFlash and DSpark are speculative decoding. They differ in how the draft tokens are made.

| | What drafts | How far it drafts before the target checks |
| --- | --- | --- |
| MTP-1 | One extra prediction module, built into the target model. The "1" is the number of extra modules | One token further. For "The cat sat", the target predicts "on" and the module predicts "the" |
| EAGLE-3 | A dedicated lightweight draft model, reused step after step | Several tokens: A, then B using A, then C using A and B. The target then checks A, B, C in one pass |

Both draft in sequence, one token per draft step. The difference is the setup and how far they go before verification. Whether EAGLE-3's tokens are rejected less often depends on the quality of its predictions, not on the method by itself.

The exact difference between the two is still an open question for me. It is saved as question 1 for this paper.

#### 11. Project ideas noted while reading

Nothing has been built. These were collected for later.

1. Build a DFlash-style parallel drafter, to see how several draft tokens are predicted in one pass and why they are not conditioned on the tokens picked before.
2. Build the DSpark Markov head: a first-order dependency where token n adjusts the scores of token n+1 before sampling.
3. Compare drafting with and without the Markov head: acceptance rate by position, and the extra latency the Markov head adds.

#### How I read with this paper

One sentence at a time, in plain English, with a pause for my acknowledgement. No skipped sentences. Technical terms and my English get corrected. Hard questions get asked back to me. Open questions are tracked and picked up when the paper reaches that section.

A change of plan made on 19 October: understand the paper first, and do not try to build every idea right away. For each paper, note five things: the problem, the method, the results, the open questions and the ideas to try. Questions and ideas are collected without stopping the reading.

#### Where I stopped

First pass, near the end of the introduction. Still to read there: the result under strict latency limits, and the open-source contributions. Then section 2, the background.

## About the questions and exercises

- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- The whole paper has not been read yet.
