---
title: "Exercise 14: Design a reusable model-quality evaluation"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 23
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Transfer exercise using evaluation-harness and HELM principles [H, R]

- **a.** For one model you might deploy, define its tasks, representative held-out examples (not used to tune it), suitable metrics, and acceptance thresholds. Which of these must change for a different task?
- **b.** Specify controls for model/tokenizer versions, prompts, decoding, dataset revisions, data leakage, and random seeds. What raw outputs and failures should you retain?
- **c.** Combine automated checks with human review against a written scoring rubric. If another model grades answers, how will you validate it against human judgments?
- **d.** Estimate uncertainty with paired resampling of the same examples for both models. Decide whether the evidence meets your predefined acceptable quality loss, rather than treating a non-significant difference as proof of equality.

## Material

- **[H]** [EleutherAI Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)
- **[R]** [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) (Liang et al.)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
