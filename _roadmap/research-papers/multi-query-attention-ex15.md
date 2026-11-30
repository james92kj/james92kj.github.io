---
title: "Exercise 15: Reconstruct and reproduce Table 1"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 24
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Translation-quality table: all eight published rows [P, S]

- **a.** Classify every column: architecture setting, probability-derived metric, or generated-translation score. Convert the reported ln(PPL) values to PPL and compare MHA with MQA.
- **b.** Specify how to reproduce every row, including local-attention and reduced-head/dimension variants. Record data splits, tokenization, parameter budget, training recipe, and greedy/beam decoding settings.
- **c.** Describe the path from model predictions to each reported score. Which cells can be recovered by arithmetic, and which need trained models, token probabilities, or generated translations?
- **d.** Use the paper's development/test sets and SacreBLEU configuration. What additional evidence is needed before interpreting a small BLEU difference as a reliable improvement?

## Material

- **[P]** [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) (Shazeer, 2019)
- **[S]** [SacreBLEU](https://github.com/mjpost/sacrebleu): reproducible BLEU, metric signatures and paired significance tests

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
