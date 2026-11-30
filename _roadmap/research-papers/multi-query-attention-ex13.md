---
title: "Exercise 13: Calculate and verify BLEU"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 22
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Translation-quality practice [S]

BLEU measures overlap of word sequences called n-grams. Reference: 'the cat sat on the blue mat'. Candidate: 'the cat sat on the mat'. Treat spaces as token boundaries and keep lowercase.

- **a.** Calculate clipped 1-, 2-, 3-, and 4-gram precisions p1...p4. Why must repeated matches be clipped to the reference counts?
- **b.** Let c and r be candidate/reference lengths. Compute BP=min(1,exp(1-r/c)), then BLEU=100\*BP\*exp((ln p1+ln p2+ln p3+ln p4)/4).
- **c.** Verify using SacreBLEU with matching settings. What version and metric signature should accompany the score? Why is corpus BLEU not generally the mean of sentence BLEUs?

## Material

- **[S]** [SacreBLEU](https://github.com/mjpost/sacrebleu): reproducible BLEU, metric signatures and paired significance tests

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
