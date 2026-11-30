---
title: "Read: DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation"
subject: research-papers
stage: "DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation"
order: 1
kind: reading
status: later   # later | doing | done
next_action: "Finish the abstract from sentence seven (the offline results), then go through the introduction one paragraph at a time."
---
## Paper

[DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation](https://arxiv.org/abs/2607.05147) · [PDF](https://arxiv.org/pdf/2607.05147)

## Notes

Discussed on 13 and 14 October 2026. Covered: why this paper was picked, the abstract (the first six sentences in detail), and how DSpark differs from EAGLE-3 and DFlash. The introduction was gone through once and not discussed in detail. These notes cover what was discussed, not the whole paper.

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

#### 9. Project ideas noted while reading

Nothing has been built. These were collected for later.

1. Build a DFlash-style parallel drafter, to see how several draft tokens are predicted in one pass and why they are not conditioned on the tokens picked before.
2. Build the DSpark Markov head: a first-order dependency where token n adjusts the scores of token n+1 before sampling.
3. Compare drafting with and without the Markov head: acceptance rate by position, and the extra latency the Markov head adds.

#### How I read with this paper

One sentence at a time, in plain English, with a pause for my acknowledgement. No skipped sentences. Technical terms and my English get corrected. Hard questions get asked back to me. Open questions are tracked and picked up when the paper reaches that section.

#### Where I stopped

First pass, in the abstract. Next: sentence seven of the abstract (the offline results), then the rest of the abstract, then a skim of the section headings and figures to finish the first pass.

## About the questions and exercises

- Discussed on 13 and 14 October 2026.
- The questions are paraphrased from my discussion notes, not word for word. The list may not be complete.
- The introduction was not finished. The whole paper has not been read yet.
