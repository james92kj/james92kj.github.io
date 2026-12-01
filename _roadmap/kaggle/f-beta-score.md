---
title: "F-beta score with β = 2"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 5
kind: reading
status: done   # later | doing | done
article: true
---

The competition turns all the answers into one number, the F-beta score with β = 2. In this score a missed motor costs four times as much as a false alarm, and that changes what a good pipeline looks like.
{: .lead}

Studied only. The function below is the formula and nothing more. My own scoring function, which matches predictions to labels and produces the three counts, is not written yet.
{: .caution}

* TOC
{:toc}

## Three counts

Every test tomogram falls into one of four cases.

| The truth | My answer | Counted as |
| --- | --- | --- |
| Motor | A point within 1000 Å of it | **TP**, true positive |
| Motor | A point farther than 1000 Å | **FN**, false negative |
| Motor | "No motor" | **FN**, false negative |
| No motor | A point | **FP**, false positive |
| No motor | "No motor" | Nothing |

Two rows deserve a second look.

- **A point in the wrong place is a miss, not a false alarm.** The host confirmed this in the [forum thread on the definition](https://www.kaggle.com/competitions/byu-locating-bacterial-flagellar-motors-2025/discussion/572551): a prediction outside the limit is treated the same as no prediction.
- **A correct "no motor" adds nothing.** There is no count for true negatives in this score. Getting an empty tomogram right only avoids a false positive.

## Precision and recall

Two simpler numbers sit underneath the score.

- **Precision** = TP ÷ (TP + FP). Of the motors I claimed, how many were real?
- **Recall** = TP ÷ (TP + FN). Of the real motors, how many did I find?

With the definitions above, precision is about not raising alarms on empty tomograms, and recall is about finding each motor in the right place.

## The formula

F-beta blends precision and recall into one number. β sets how much more recall counts.

```text
F-beta = (1 + β²) · precision · recall / (β² · precision + recall)
```

Written with the raw counts, it is easier to read:

```text
F-beta = (1 + β²)·TP / ((1 + β²)·TP + β²·FN + FP)
```

With β = 2:

```text
F2 = 5·TP / (5·TP + 4·FN + FP)
```

The numbers come straight from β. β² is 2 × 2 = 4, and 1 + β² is 5. So TP is multiplied by 5 and FN by 4.

The same formula as a function:

```python
def fbeta(tp, fn, fp, beta=2.0):
    b2 = beta ** 2
    denominator = (1 + b2) * tp + b2 * fn + fp
    return (1 + b2) * tp / denominator if denominator else 0.0
```

Reading the code:

- `beta ** 2` is β squared. In Python, two stars mean "to the power of".
- **`denominator`** is the bottom of the fraction.
- **`if denominator else 0.0`** covers the case where all three counts are zero. Dividing by zero is an error, so the function returns 0 in that case.

## What β = 2 does

Look at the bottom of the fraction. A miss (FN) is multiplied by 4. A false alarm (FP) is multiplied by 1.

The effect is clearest next to F1, the same score with β = 1, which treats both mistakes equally. Start from 4 correct motors and add two mistakes of one kind.

| Mistakes | F1 | F2 |
| --- | ---: | ---: |
| 2 false alarms (FP = 2) | 0.80 | 0.91 |
| 2 missed motors (FN = 2) | 0.80 | 0.71 |

```python
print(round(fbeta(4, fn=0, fp=2, beta=1), 2), round(fbeta(4, fn=0, fp=2), 2))   # 0.8 0.91
print(round(fbeta(4, fn=2, fp=0, beta=1), 2), round(fbeta(4, fn=2, fp=0), 2))   # 0.8 0.71
```

F1 cannot tell the two apart. F2 punishes the misses much harder.

## An example with 10 tomograms

Six tomograms have a motor and four are empty. Three imaginary models answer them.

| Model | TP | FN | FP | F2 |
| --- | ---: | ---: | ---: | ---: |
| Careful: finds 4, misses 2, one false alarm | 4 | 2 | 1 | 20 ÷ 29 = 0.69 |
| Bold: finds all 6, three false alarms | 6 | 0 | 3 | 30 ÷ 33 = 0.91 |
| Says "no motor" for everything | 0 | 6 | 0 | 0 |

```python
print(round(fbeta(tp=4, fn=2, fp=1), 2))   # 0.69
print(round(fbeta(tp=6, fn=0, fp=3), 2))   # 0.91
print(round(fbeta(tp=0, fn=6, fp=0), 2))   # 0.0
```

Worked out by hand for the careful model:

- Precision = 4 ÷ (4 + 1) = 0.80. It claimed 5 motors and 4 were real.
- Recall = 4 ÷ (4 + 2) = 0.67. There were 6 real motors and it found 4.
- F2 = 5 × 4 ÷ (5 × 4 + 4 × 2 + 1) = 20 ÷ 29 = 0.69.

And for the bold model:

- Precision = 6 ÷ (6 + 3) = 0.67.
- Recall = 6 ÷ (6 + 0) = 1.00.
- F2 = 5 × 6 ÷ (5 × 6 + 4 × 0 + 3) = 30 ÷ 33 = 0.91.

The bold model makes three times as many false alarms and still scores much higher.

## What it means for decisions

- **Answering "no motor" everywhere scores zero.** Without a single true positive, the top of the fraction is zero.
- **When unsure whether there is a motor, a point is usually the better answer.** If the tomogram is empty, the point costs 1 in the bottom of the fraction. If the tomogram has a motor and I say "no motor", it costs 4.
- **A point only helps if it is in the right place.** On a tomogram with a motor, a point outside the limit is still a miss.
- **The confidence cut-off is the setting that controls this.** My pipeline keeps boxes with a confidence of at least 0.45. A lower cut-off means fewer misses and more false alarms, which F2 tends to reward. I have not tuned it yet.

## What is still to do

The formula needs three counts, and the counts come from comparing my answers with the labels. That comparison is the real work:

1. For each tomogram, take my answer and the true motor.
2. Use the tomogram's voxel spacing to decide hit or miss, as in [Distance tolerance in ångströms](/roadmap/kaggle/distance-tolerance-angstroms/).
3. Add up TP, FN and FP, then apply the formula.
4. Test it on a few hand-made cases where I know the right score.

This is the next step in my plan. Until it exists I have no local score.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| TP (true positive) | There is a motor and my point is within 1000 Å of it. |
| FN (false negative) | There is a motor and I missed it: I said "no motor" or pointed too far away. |
| FP (false positive) | There is no motor and I pointed somewhere anyway. A false alarm. |
| Precision | Of the motors I claimed, the share that were real. |
| Recall | Of the real motors, the share that I found. |
| β (beta) | The number that sets how much more recall counts than precision. Here it is 2. |
| F1 | The score with β = 1. A miss and a false alarm cost the same. |
| F2 | The score with β = 2. A miss costs four times as much as a false alarm. |
| Cut-off | The confidence below which a box is thrown away. Also called a threshold. |

## Check yourself

<details markdown="1">
<summary>Eight tomograms have motors and two are empty. The model finds 6, misses 2, and raises a false alarm on one empty tomogram. What is F2?</summary>

TP = 6, FN = 2, FP = 1. F2 = 5 × 6 ÷ (5 × 6 + 4 × 2 + 1) = 30 ÷ 39 ≈ 0.77.

</details>

<details markdown="1">
<summary>Which is worse: one missed motor, or three false alarms?</summary>

One missed motor. It adds 4 to the bottom of the fraction, and three false alarms add 3. With 5 correct motors, one miss gives 25 ÷ 29 ≈ 0.86 and three false alarms give 25 ÷ 28 ≈ 0.89.

</details>

<details markdown="1">
<summary>The model points at a motor but lands 1,500 Å away. Is that a false positive or a false negative?</summary>

A false negative. The tomogram has a motor and it was not found within the limit, so it counts as a miss.

</details>

> **In one line:** F2 = 5·TP ÷ (5·TP + 4·FN + FP), so a miss costs four times as much as a false alarm.

Next: [Slice-by-slice detection with a 2D detector](/roadmap/kaggle/slice-by-slice-detection/)
