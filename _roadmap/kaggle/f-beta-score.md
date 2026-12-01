---
title: "F-beta score with β = 2"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 5
kind: reading
status: done   # later | doing | done
---

Studied only. I have not written my own scoring function yet.

## What it is

The competition metric. It counts three things over all test tomograms:

- **TP** (true positive): a predicted point within 1000 Å of the true motor.
- **FN** (false negative): a real motor that was missed, or predicted too far away.
- **FP** (false positive): a motor predicted where there is none.

```
F-beta = (1 + β²)·TP / ((1 + β²)·TP + β²·FN + FP)
```

With β = 2 this becomes:

```
F2 = 5·TP / (5·TP + 4·FN + FP)
```

## What β = 2 does

A missed motor (FN) costs four times as much as a false alarm (FP). So recall matters more than precision.

## Example

Start from 4 correct motors.

| Mistakes | F2 |
| --- | ---: |
| 2 false alarms (FP = 2) | 20 / 22 = 0.91 |
| 2 missed motors (FN = 2) | 20 / 28 = 0.71 |

The same number of mistakes gives a lower score when the mistakes are misses.
