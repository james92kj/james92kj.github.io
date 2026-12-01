---
title: "One answer per tomogram"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 8
kind: exercise
status: done   # later | doing | done
article: true
---

After detection and merging there are still several candidate points, and the submission has room for one. The last step is a rule: take the most confident point, or answer "no motor" when there is none.
{: .lead}

* TOC
{:toc}

## Where this step sits

<figure>
<svg viewBox="0 0 640 96" role="img" aria-label="The pipeline for one tomogram: 300 slices, then 27 boxes, then 8 points, then 1 answer." font-family="IBM Plex Mono, ui-monospace, monospace" font-size="12" fill="var(--text2)">
<rect x="10" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="74" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">300 slices</text>
<text x="74" y="86" text-anchor="middle">one tomogram</text>
<line x1="144" y1="41" x2="164" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="164,37 164,45 172,41" fill="var(--wire)"/>
<rect x="174" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="238" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">27 boxes</text>
<text x="238" y="86" text-anchor="middle">detect on every slice</text>
<line x1="308" y1="41" x2="328" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="328,37 328,45 336,41" fill="var(--wire)"/>
<rect x="338" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="402" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">8 points</text>
<text x="402" y="86" text-anchor="middle">merge close ones</text>
<line x1="472" y1="41" x2="492" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="492,37 492,45 500,41" fill="var(--wire)"/>
<rect x="502" y="14" width="128" height="54" rx="6" fill="var(--blue-bg)" stroke="var(--blue)" stroke-width="2"/>
<text x="566" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--blue-ink)">1 answer</text>
<text x="566" y="86" text-anchor="middle">keep the best</text>
</svg>
<figcaption>The pipeline for one tomogram. This page covers the last arrow.</figcaption>
</figure>

The input is the list of points left after [3D non-maximum suppression](/roadmap/kaggle/nms-3d-distance/), sorted with the most confident first.

## The rule

- **If any point is left, the first one is the answer.** It is the most confident box the detector drew anywhere in the tomogram.
- **If no point is left, the answer is `-1, -1, -1`.** That happens when no box on any slice reached the confidence cut-off of 0.45.

```python
if final:
    best = final[0]
    prediction = (best["z"], best["y"], best["x"])
else:
    prediction = (-1, -1, -1)
```

For `tomo_00e047` this printed:

```text
prediction (z, y, x): (164, 544, 602) | truth: (169, 546, 603)
```

## Why one point is enough

A test tomogram holds zero or one motor. So there is never a second motor to report, and the only question is which candidate is the real one. Taking the most confident candidate is the simplest answer to that question.

The same rule also makes the "whether" decision. There is no separate step that asks "is there a motor in this tomogram?". The answer is "no motor" exactly when the detector never reached 0.45 on any slice. So the cut-off does two jobs: it filters boxes, and it decides between a point and "no motor".

## The three steps as one function

A tomogram folder goes in. One `(z, y, x)`, its confidence and the number of slices come out.

```python
def predict_tomogram(tomo_dir):
    slice_files = sorted(f for f in os.listdir(tomo_dir) if f.endswith(".jpg"))
    detections = []
    for start in range(0, len(slice_files), BATCH):
        paths = [f"{tomo_dir}/{f}" for f in slice_files[start:start + BATCH]]
        for j, result in enumerate(model(paths, conf=CONF, verbose=False)):
            for (x1, y1, x2, y2), c in zip(result.boxes.xyxy.tolist(), result.boxes.conf.tolist()):
                detections.append({"z": start + j, "y": round((y1 + y2) / 2), "x": round((x1 + x2) / 2), "confidence": c})
    final = nms_3d(detections, distance_threshold=24 * 0.2)
    if not final:
        return -1, -1, -1, 0.0, len(slice_files)
    best = final[0]
    return best["z"], best["y"], best["x"], best["confidence"], len(slice_files)
```

Reading the last lines:

- **`if not final:`** is true when the list is empty, which means no box passed the cut-off.
- **The function returns five values at once**: `z`, `y`, `x`, the confidence, and the number of slices. The last two are only used for the progress line that is printed for each tomogram.
- **`0.0`** is returned as the confidence when there is no motor, so the caller always gets a number.

The function has three parts, and each has its own page:

1. The two nested loops are [slice-by-slice detection](/roadmap/kaggle/slice-by-slice-detection/).
2. The call to `nms_3d` is [3D non-maximum suppression](/roadmap/kaggle/nms-3d-distance/).
3. The last four lines are the rule on this page.

## Every test tomogram, then the file

```python
import pandas as pd

sample = pd.read_csv(f"{DATA}/sample_submission.csv")
print("sample_submission columns:", list(sample.columns))

rows = []
t0 = time.time()
for tomo_id in sorted(os.listdir(test_dir)):
    z, y, x, conf, n = predict_tomogram(f"{test_dir}/{tomo_id}")
    print(f"{tomo_id}: {n} slices -> ({z}, {y}, {x}) confidence {conf:.2f}  [{time.time() - t0:.0f} s]")
    rows.append({"tomo_id": tomo_id, "Motor axis 0": z, "Motor axis 1": y, "Motor axis 2": x})

submission = pd.DataFrame(rows)
submission.to_csv("submission.csv", index=False)
print(submission)
```

Output:

```text
sample_submission columns: ['tomo_id', 'Motor axis 0', 'Motor axis 1', 'Motor axis 2']
tomo_003acc: 500 slices -> (-1, -1, -1) confidence 0.00  [42 s]
tomo_00e047: 300 slices -> (164, 544, 602) confidence 0.79  [49 s]
tomo_01a877: 300 slices -> (142, 641, 285) confidence 0.78  [60 s]
       tomo_id  Motor axis 0  Motor axis 1  Motor axis 2
0  tomo_003acc            -1            -1            -1
1  tomo_00e047           164           544           602
2  tomo_01a877           142           641           285
```

Reading the code and the output:

- **`sorted(os.listdir(test_dir))`** gives the names of the test tomograms in a fixed order.
- **`z, y, x, conf, n = predict_tomogram(...)`** takes the five returned values apart into five names.
- **`{conf:.2f}`** prints the confidence with two decimals.
- **`time.time() - t0`** is the number of seconds since the loop started. So the time in square brackets is a running total, not the time for that one tomogram. The second tomogram took 49 − 42 = 7 seconds.

Printing the columns of `sample_submission.csv` first is a cheap check that my file uses exactly the same names.

## Result on the three practice tomograms

The three visible test tomograms are copies of training ones, so the answers can be checked against the label file.

| Tomogram | Slices | Prediction (z, y, x) | Label | Distance | Tolerance |
| --- | ---: | --- | --- | ---: | ---: |
| `tomo_003acc` | 500 | -1, -1, -1 | no motor | | |
| `tomo_00e047` | 300 | 164, 544, 602 | 169, 546, 603 | 5.5 voxels (85 Å) | 64 voxels |
| `tomo_01a877` | 300 | 142, 641, 285 | 147, 638, 286 | 5.9 voxels (78 Å) | 76 voxels |

All three are correct.

- **The empty tomogram was handled.** No box passed the cut-off on any of its 500 slices, so the answer is "no motor".
- **Both motors are found within 6 voxels**, against a limit of more than 60.
- **Both are predicted 5 slices before the labelled slice.** The detector's most confident slice sits a little before the label. Two tomograms are too few to call it a pattern, and the error is far inside the tolerance.

## What this result does and does not show

It shows the code works from start to finish: the file has the right shape, the empty case is handled, and the coordinates are in the right order.

It does not show that the model is good. These three tomograms are in the training set, so the model may have seen them while it was being trained. A real measure needs tomograms the model has not seen.
{: .caution}

## Time

| | CPU | GPU (Tesla T4) |
| --- | ---: | ---: |
| `tomo_00e047`, 300 slices | 60 s | 13 s |
| All three practice tomograms | 225 s | 60 s |

The hidden test set has about 900 tomograms, and the whole run must finish in 12 hours.

- **On GPU:** 60 seconds for three tomograms is 20 seconds each. 20 × 900 = 18,000 seconds, which is 5 hours.
- **On CPU:** 225 seconds for three tomograms is 75 seconds each. 75 × 900 = 67,500 seconds, which is almost 19 hours. That is over the limit.

So the submitted notebook has to run with the GPU on. Both figures are estimates from three tomograms. The first tomogram in the run, with 500 slices, took 42 seconds on GPU, so the real total could be higher.

I submitted this notebook, version 6, on 26 November 2026. It was my first real submission to the competition.

## What the rule throws away

- **The length of the run.** A real motor gave 19 boxes in a row and a false alarm gave 1 to 4. The rule looks only at the single highest confidence and ignores how many slices agree.
- **Every other candidate.** If the top point is a false alarm and the real motor is second, the answer is wrong, and nothing in the rule can notice.
- **Any tuning of the cut-off.** 0.45 is the host's value. Because a miss costs four times as much as a false alarm in the [F2 score](/roadmap/kaggle/f-beta-score/), a lower cut-off may score better. Choosing it properly needs a validation score, which I do not have yet.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Pipeline | The chain of steps that turns a tomogram into one answer. |
| Candidate | One point `(z, y, x)` with a confidence, made from one box. |
| Cut-off | The confidence below which a box is thrown away. Here it is 0.45. |
| Practice tomogram | One of the 3 test tomograms a notebook can see. They are copies of training tomograms. |
| Hidden test set | The roughly 900 tomograms Kaggle scores on. I never see them. |
| Submission | The file `submission.csv`, or the act of sending the notebook to be scored. |
| Validation | Testing on held-back data whose answers are known, to get my own score. |
| Tolerance | How far a prediction may be from the true motor: 1000 Å. |

## Check yourself

<details markdown="1">
<summary>The detector draws no box above 0.45 anywhere in a tomogram. What goes into the submission?</summary>

`-1, -1, -1`. With no candidates, `nms_3d` returns an empty list and the function returns the "no motor" answer.

</details>

<details markdown="1">
<summary>The practice run got all three tomograms right. Why is that not a score?</summary>

The three tomograms are copies of training tomograms, so the model may already have seen them. It also is only three samples. The run checks the code, not the model.

</details>

<details markdown="1">
<summary>After merging, the points are (0.62, slice 40) and (0.58, slices 120, 126 and 131 at the same place). Which does the rule pick, and what does it ignore?</summary>

It picks the point on slice 40, because 0.62 is the highest confidence. It ignores that the other location was found on several slices, which is how a real motor usually looks.

</details>

> **In one line:** the most confident point that survives is the answer, and no point at all means "no motor".

Next: [Offline install for a code competition](/roadmap/kaggle/offline-install/)
