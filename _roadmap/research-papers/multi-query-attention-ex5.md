---
title: "Exercise 5: Complete the KV-cache exercise we deferred"
subject: research-papers
stage: "Fast Transformer Decoding: One Write-Head is All You Need"
order: 14
kind: exercise
status: later   # later | doing | done
next_action:
---
## What to do

**Where in the paper.** Previously requested hand calculation; all values below are exercise assumptions

One layer; 10 sequences; 2,048 cached tokens per sequence; 8 query heads; 128 numbers in each key and each value; 2 bytes per number. Count only stored K/V. MHA has 8 KV heads; MQA has 1.

- **a.** How many bytes does one key-and-value pair occupy? Scale that to one sequence and one KV head.
- **b.** What are the total MHA and MQA cache sizes across all 10 sequences? Show every multiplication.
- **c.** Convert both totals to MiB using 1 MiB=1,048,576 bytes. Calculate their ratio and percentage reduction.
- **d.** Derive a general formula including layer count. What changes if token count doubles or bytes per number halve? How does MB differ from MiB?

## Material

- [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150)

## Attempts

### Attempt 1

**Tried:**

**Result:**

## Final solution

Not written yet.
