---
title: 'Point detection with a "no motor" answer'
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 3
kind: reading
status: done   # later | doing | done
article: true
---

The task is to say where the motor is, not only whether there is one. Each tomogram gets one answer: a point `(z, y, x)`, or "no motor".
{: .lead}

* TOC
{:toc}

## What goes in and what comes out

| Part | What it is |
| --- | --- |
| Goes in | One tomogram: a folder of a few hundred slices |
| Comes out | One position `(z, y, x)` for the motor, or `-1, -1, -1` for "no motor" |
| Counts as correct | The position is close enough to the true motor, or the answer is "no motor" for an empty tomogram |

The thing to find is the flagellar motor: a tiny machine in the cell wall that spins the bacterium's tail. On a slice it looks like a small, faint, round blob.

## Detection, not classification

**Classification** picks a label for the whole sample, such as "has a motor" or "has no motor". **Detection** finds where something is.

This task is detection. Saying "there is a motor" is not enough. The answer must also say where, and a motor placed in the wrong spot is scored as a miss.

So the pipeline has to make two decisions for every tomogram:

1. **Whether:** is there a motor at all?
2. **Where:** if there is, at which `(z, y, x)`?

In my first pipeline both decisions come from the same number, the detector's confidence. The [last step of the pipeline](/roadmap/kaggle/one-answer-per-tomogram/) shows how.

## What the label file looks like

`train_labels.csv` has one row for each motor, not one row for each tomogram.

```python
import pandas as pd

DATA = "/kaggle/input/competitions/byu-locating-bacterial-flagellar-motors-2025"
labels = pd.read_csv(f"{DATA}/train_labels.csv")

print(labels.shape)
print(labels["tomo_id"].nunique())
```

Output:

```text
(737, 10)
648
```

`labels.shape` gives the size of the table as (rows, columns). `nunique()` counts how many different values a column has, so it counts each tomogram once, however many rows it has.

There are 737 rows for 648 tomograms. Three tomograms show the three cases.

```python
cols = ["tomo_id", "Motor axis 0", "Motor axis 1", "Motor axis 2", "Number of motors"]
print(labels.loc[labels.tomo_id.isin(["tomo_003acc", "tomo_00e047", "tomo_00e463"]), cols])
```

Output:

```text
       tomo_id  Motor axis 0  Motor axis 1  Motor axis 2  Number of motors
0  tomo_003acc          -1.0          -1.0          -1.0                 0
1  tomo_00e047         169.0         546.0         603.0                 1
2  tomo_00e463         235.0         403.0         137.0                 6
3  tomo_00e463         243.0         363.0         153.0                 6
4  tomo_00e463         222.0         379.0         144.0                 6
5  tomo_00e463         225.0         262.0         628.0                 6
6  tomo_00e463         225.0         241.0         643.0                 6
7  tomo_00e463         231.0         289.0         632.0                 6
```

- **No motor:** one row, with `-1` in all three position columns.
- **One motor:** one row, with the position.
- **Several motors:** one row for each motor, and the same count repeated in `Number of motors`.

## How many motors a tomogram has

To count tomograms, the table first has to be reduced to one row for each tomogram.

```python
tomos = labels.drop_duplicates("tomo_id")
print(tomos["Number of motors"].value_counts().sort_index())
```

Output:

```text
Number of motors
0     286
1     313
2      30
3       6
4       9
6       3
10      1
Name: count, dtype: int64
```

Reading the code:

- **`drop_duplicates("tomo_id")`** keeps the first row for each tomogram and throws away the repeats. The result has 648 rows, one for each tomogram.
- **`value_counts()`** counts how many tomograms have each value of `Number of motors`.
- **`sort_index()`** puts the result in order of that value, from 0 motors up to 10.

Reading the output: 286 tomograms have 0 motors, 313 have 1, 30 have 2, and so on. One tomogram has 10.

| Motors | Tomograms | Share |
| --- | ---: | ---: |
| None | 286 | 44% |
| One | 313 | 48% |
| Two or more | 49 | 8% |

Almost half of the training tomograms are empty. A pipeline that always answers with a point would raise a false alarm on every one of them.

## Train and test differ

The hidden test set has about 900 tomograms, and each holds zero or one motor. The training set also has 49 tomograms with two or more motors, up to 10.

This shapes the answer in two ways.

- The submission has room for exactly one point for each tomogram. There is no way to give two.
- The pipeline needs a rule that reduces everything the model finds to one point. Mine keeps the most confident one.

## The submission file

One row for each test tomogram, with four columns.

```text
tomo_id,Motor axis 0,Motor axis 1,Motor axis 2
tomo_003acc,-1,-1,-1
tomo_00e047,164,544,602
tomo_01a877,142,641,285
```

This is the file my inference kernel wrote for the three practice tomograms. The first row is a "no motor" answer. Writing it takes a list of rows and one call:

```python
rows = []
for tomo_id in sorted(os.listdir(test_dir)):
    z, y, x, conf, n = predict_tomogram(f"{test_dir}/{tomo_id}")
    rows.append({"tomo_id": tomo_id, "Motor axis 0": z, "Motor axis 1": y, "Motor axis 2": x})

submission = pd.DataFrame(rows)
submission.to_csv("submission.csv", index=False)
```

Reading the code:

- **`rows`** is a list. Each item is a small dictionary for one tomogram: its name and the three numbers of the answer.
- **`pd.DataFrame(rows)`** turns that list into a table with one row for each tomogram.
- **`to_csv("submission.csv", index=False)`** writes the table to a file. `index=False` stops pandas from adding its own row numbers as an extra column, which would make the file invalid.

The column names must match `sample_submission.csv` exactly, and the file must be called `submission.csv`.

## Why the place matters

The motor of `tomo_00e047` is at `(169, 546, 603)`.

| Answer | Distance from the motor | Result |
| --- | ---: | --- |
| `(170, 550, 600)` | 5.1 voxels | Correct |
| `(169, 546, 800)` | 197 voxels | Wrong, scored as a miss |
| `-1, -1, -1` | | Wrong, scored as a miss |

The second and third answers get the same score. How close is close enough is covered in [Distance tolerance in ångströms](/roadmap/kaggle/distance-tolerance-angstroms/).

## A known problem in the labels

The forum thread "Possible inconsistencies in the train_labels.csv" points out tomograms where the stated count and the number of rows disagree. This check finds them.

```python
rows_found = labels[labels["Number of motors"] > 0].groupby("tomo_id").size()
stated = tomos.set_index("tomo_id")["Number of motors"]

check = pd.DataFrame({"stated": stated[rows_found.index], "rows_found": rows_found})
print(check[check.stated != check.rows_found])
```

Output:

```text
             stated  rows_found
tomo_id                        
tomo_2b3cdf       2           1
tomo_62eea8       2           1
tomo_c84b8e       2           1
tomo_e6f7f7       2           1
```

Reading the code:

- **`groupby("tomo_id").size()`** counts the rows for each tomogram. Tomograms with no motor are left out first, because their single row is not a motor.
- **`stated`** is the number each tomogram claims in `Number of motors`.
- **`check`** puts the two counts side by side, and the last line prints only the tomograms where they differ.

Four tomograms say they have two motors but give the position of only one. It does not affect inference with a borrowed model. It will matter when I train my own, because a motor with no label teaches the model that a real motor is background.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Classification | Picking a label for the whole sample, such as "motor" or "no motor". |
| Detection | Finding where something is, not only whether it is there. |
| Label | The known correct answer for a training tomogram. |
| False alarm | Saying there is a motor in a tomogram that has none. |
| Miss | A real motor that was not found, or was placed too far away. |
| Submission | The file `submission.csv`, with one answer for each test tomogram. |
| Test set | The tomograms the score is measured on. The real one is hidden. |
| DataFrame | The pandas word for a table with named columns. |

## Check yourself

<details markdown="1">
<summary>Why does the label file have 737 rows when there are only 648 tomograms?</summary>

It has one row for each motor. A tomogram with six motors has six rows, and a tomogram with no motor still has one row with `-1` positions.

</details>

<details markdown="1">
<summary>The model is sure a tomogram has a motor but puts it 300 voxels from the true centre. How is that scored?</summary>

As a miss, the same as answering `-1, -1, -1`. The largest allowed distance in the training data is 154 voxels, and for most tomograms it is between 51 and 76.

</details>

<details markdown="1">
<summary>A training tomogram has 4 motors. Can a test tomogram look like that?</summary>

No. Every test tomogram holds zero or one motor, so the answer is always one point or "no motor".

</details>

> **In one line:** a 3D scan goes in, and one point or "nothing" comes out; the point only counts if it is in the right place.

Next: [Distance tolerance in ångströms](/roadmap/kaggle/distance-tolerance-angstroms/)
