---
title: "3D non-maximum suppression by distance"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 7
kind: exercise
status: done   # later | doing | done
article: true
---

The detector finds the same motor again on every slice it appears on. Non-maximum suppression keeps the most confident candidate and removes the others that sit on the same spot. Here the candidates are points in 3D, so "same spot" is measured by distance.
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
<rect x="338" y="14" width="128" height="54" rx="6" fill="var(--blue-bg)" stroke="var(--blue)" stroke-width="2"/>
<text x="402" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--blue-ink)">8 points</text>
<text x="402" y="86" text-anchor="middle">merge close ones</text>
<line x1="472" y1="41" x2="492" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="492,37 492,45 500,41" fill="var(--wire)"/>
<rect x="502" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="566" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">1 answer</text>
<text x="566" y="86" text-anchor="middle">keep the best</text>
</svg>
<figcaption>The pipeline for one tomogram. This page covers the second arrow.</figcaption>
</figure>

The input is the list of 27 candidate points from [slice-by-slice detection](/roadmap/kaggle/slice-by-slice-detection/). Each one is a dictionary with `z`, `y`, `x` and `confidence`.

## The problem

On `tomo_00e047` the detector kept 27 boxes. Nineteen of them are the one real motor, seen on slices 161 to 179 at almost the same `(y, x)`. They are 19 copies of one finding, and the pipeline needs one.

The name describes the fix. Keep the **maximum**, the most confident candidate, and **suppress** the candidates near it that are not the maximum.

## Why not the ordinary kind

Ordinary non-maximum suppression works on boxes in one picture. It measures how much two boxes overlap, and removes the weaker box when the overlap is large.

The overlap is measured with a number called **IoU**, short for intersection over union. It is the area the two boxes share, divided by the area they cover together. It is 0 when the boxes do not touch and 1 when they are the same box.

That does not fit here, for two reasons.

- **The copies are on different slices.** Two boxes on slices 164 and 165 are in different pictures, so they have no overlap to measure.
- **After the first step there are no boxes left.** Each candidate is a point `(z, y, x)`, and points do not overlap.

Points do have a distance between them. So the 3D version asks a different question: are these two points closer than a threshold?

## The algorithm

1. Sort the candidates by confidence, highest first.
2. Take the first one. It is the most confident candidate left. Keep it.
3. Remove every other candidate that is within the distance threshold of it.
4. Go back to step 2 with what remains, until nothing remains.

```python
import numpy as np

def nms_3d(detections, distance_threshold):
    detections = sorted(detections, key=lambda d: d["confidence"], reverse=True)
    kept = []
    while detections:
        best = detections.pop(0)          # most confident box left
        kept.append(best)
        detections = [d for d in detections  # drop its close neighbours
                      if np.sqrt((d["z"] - best["z"])**2 + (d["y"] - best["y"])**2 + (d["x"] - best["x"])**2) > distance_threshold]
    return kept
```

Line by line:

- **`sorted(..., reverse=True)`** puts the highest confidence first. It also makes a new list, so the caller's list is not changed.
- **`key=lambda d: d["confidence"]`** tells `sorted` what to compare: for each candidate `d`, use its confidence. A `lambda` is a small function written in one line.
- **`while detections:`** keeps looping as long as the list is not empty.
- **`detections.pop(0)`** removes the first item from the list and returns it.
- **The line that starts with `detections = [d for d in detections`** builds a new list from the old one. It goes through every candidate `d` and keeps it only if the test after `if` is true. This one-line way of building a list is called a list comprehension. Here the test is "farther than the threshold from `best`", so everything closer is dropped.
- **`np.sqrt(dz² + dy² + dx²)`** is the straight-line distance between two points in 3D, in voxels.
- **`kept`** comes back sorted by confidence, because each round takes the most confident candidate that is left. So `kept[0]` is always the best one overall.

## A small example by hand

Four made-up candidates, all at `y` = 100 and `x` = 100 except the last, with a threshold of 4.8.

| Name | z | y | x | Confidence |
| --- | ---: | ---: | ---: | ---: |
| A | 10 | 100 | 100 | 0.9 |
| B | 12 | 100 | 100 | 0.8 |
| C | 20 | 100 | 100 | 0.7 |
| D | 21 | 103 | 100 | 0.6 |

**Round 1.** A has the highest confidence, so A is kept. Then each of the others is measured against A.

- B is 2 slices away: distance 2. That is under 4.8, so B is dropped.
- C is 10 slices away: distance 10. C stays.
- D is 11 slices and 3 rows away: distance √(11² + 3²) = √130 ≈ 11.4. D stays.

**Round 2.** C is the most confident one left, so C is kept.

- D is 1 slice and 3 rows from C: distance √(1² + 3²) = √10 ≈ 3.2. That is under 4.8, so D is dropped.

Nothing is left, so the loop stops. The result is A and C: two separate spots, each shown by its most confident candidate.

## The threshold

```python
final = nms_3d(all_detections, distance_threshold=24 * 0.2)   # 4.8 voxels
```

The value comes from the host's notebook: the size of the training boxes, 24 pixels, times a setting of 0.2. The host calls that setting an IoU threshold, but in the code it is only a fraction of the box size. The result is a plain distance: two candidates within 4.8 voxels of each other count as the same spot.

A **threshold** is a limit that a decision depends on. Here the decision is "same spot or not", and the limit is 4.8 voxels.

## A trace on the real boxes

This is what each round did to the 27 boxes.

| Round | Kept: slice, (y, x), confidence | Dropped (slices) | Left |
| ---: | --- | --- | ---: |
| 1 | 164, (544, 602), 0.79 | 161, 162, 163, 165, 166, 167, 168 | 19 |
| 2 | 170, (545, 602), 0.73 | 169, 171, 172, 173 | 14 |
| 3 | 174, (545, 599), 0.71 | 175, 176 | 11 |
| 4 | 95, (522, 551), 0.60 | 96, 97, 98 | 7 |
| 5 | 110, (543, 591), 0.59 | 111 | 5 |
| 6 | 178, (543, 603), 0.55 | 177, 179 | 2 |
| 7 | 69, (376, 157), 0.49 | none | 1 |
| 8 | 192, (328, 388), 0.47 | none | 0 |

Round 1 shows how the threshold works. Slice 168 is 4 slices from slice 164 and one pixel off in `y`, so its distance is √(4² + 1²) ≈ 4.1 voxels. That is under 4.8, so it is dropped. Slice 169 is 5 slices away, so its distance is at least 5 voxels. That is over 4.8, so it survives round 1.

## Result

```text
after merging: 8
{'z': 164, 'y': 544, 'x': 602, 'confidence': 0.7922367453575134}
{'z': 170, 'y': 545, 'x': 602, 'confidence': 0.7333463430404663}
{'z': 174, 'y': 545, 'x': 599, 'confidence': 0.7075716853141785}
{'z': 95, 'y': 522, 'x': 551, 'confidence': 0.596214234828949}
{'z': 110, 'y': 543, 'x': 591, 'confidence': 0.5915013551712036}
{'z': 178, 'y': 543, 'x': 603, 'confidence': 0.5515609383583069}
{'z': 69, 'y': 376, 'x': 157, 'confidence': 0.4917793571949005}
{'z': 192, 'y': 328, 'x': 388, 'confidence': 0.4694755971431732}
```

27 boxes became 8 points.

<figure>
<svg viewBox="0 0 640 250" role="img" aria-label="The same 27 boxes after 3D non-maximum suppression. Eight are kept and nineteen are dropped. Four of the kept points belong to the one motor, at slices 164, 170, 174 and 178." font-family="IBM Plex Mono, ui-monospace, monospace" font-size="12" fill="var(--text2)">
<line x1="52" y1="157.3" x2="624" y2="157.3" stroke="var(--line)" stroke-width="1"/>
<text x="44" y="161.3" text-anchor="end">0.5</text>
<line x1="52" y1="118.7" x2="624" y2="118.7" stroke="var(--line)" stroke-width="1"/>
<text x="44" y="122.7" text-anchor="end">0.6</text>
<line x1="52" y1="80.0" x2="624" y2="80.0" stroke="var(--line)" stroke-width="1"/>
<text x="44" y="84.0" text-anchor="end">0.7</text>
<line x1="52" y1="41.3" x2="624" y2="41.3" stroke="var(--line)" stroke-width="1"/>
<text x="44" y="45.3" text-anchor="end">0.8</text>
<line x1="52" y1="196" x2="624" y2="196" stroke="var(--line2)" stroke-width="1"/>
<line x1="52.0" y1="196" x2="52.0" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="52.0" y="214" text-anchor="middle">60</text>
<line x1="133.7" y1="196" x2="133.7" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="133.7" y="214" text-anchor="middle">80</text>
<line x1="215.4" y1="196" x2="215.4" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="215.4" y="214" text-anchor="middle">100</text>
<line x1="297.1" y1="196" x2="297.1" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="297.1" y="214" text-anchor="middle">120</text>
<line x1="378.9" y1="196" x2="378.9" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="378.9" y="214" text-anchor="middle">140</text>
<line x1="460.6" y1="196" x2="460.6" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="460.6" y="214" text-anchor="middle">160</text>
<line x1="542.3" y1="196" x2="542.3" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="542.3" y="214" text-anchor="middle">180</text>
<line x1="624.0" y1="196" x2="624.0" y2="200" stroke="var(--line2)" stroke-width="1"/>
<text x="624.0" y="214" text-anchor="middle">200</text>
<text x="338" y="242" text-anchor="middle">slice number (z)</text>
<text x="12" y="14">confidence</text>
<line x1="52" y1="176.7" x2="624" y2="176.7" stroke="var(--wire)" stroke-width="1"/>
<text x="624" y="190.7" text-anchor="end">cut-off 0.45</text>
<line x1="497.3" y1="36" x2="497.3" y2="196" stroke="var(--line2)" stroke-width="1"/>
<text x="503.3" y="32">label: slice 169</text>
<circle cx="199.1" cy="135.8" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 96, y 521, x 552, confidence 0.56</title></circle>
<circle cx="203.2" cy="152.8" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 97, y 521, x 553, confidence 0.51</title></circle>
<circle cx="207.3" cy="136.5" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 98, y 521, x 552, confidence 0.55</title></circle>
<circle cx="260.4" cy="166.6" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 111, y 545, x 594, confidence 0.48</title></circle>
<circle cx="464.7" cy="175.7" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 161, y 544, x 603, confidence 0.45</title></circle>
<circle cx="468.7" cy="99.0" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 162, y 544, x 602, confidence 0.65</title></circle>
<circle cx="472.8" cy="52.9" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 163, y 544, x 602, confidence 0.77</title></circle>
<circle cx="481.0" cy="49.2" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 165, y 544, x 602, confidence 0.78</title></circle>
<circle cx="485.1" cy="54.9" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 166, y 544, x 601, confidence 0.77</title></circle>
<circle cx="489.2" cy="58.0" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 167, y 545, x 602, confidence 0.76</title></circle>
<circle cx="493.3" cy="66.4" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 168, y 545, x 602, confidence 0.74</title></circle>
<circle cx="497.3" cy="70.9" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 169, y 545, x 602, confidence 0.72</title></circle>
<circle cx="505.5" cy="70.3" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 171, y 545, x 601, confidence 0.73</title></circle>
<circle cx="509.6" cy="72.9" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 172, y 546, x 599, confidence 0.72</title></circle>
<circle cx="513.7" cy="68.3" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 173, y 545, x 599, confidence 0.73</title></circle>
<circle cx="521.9" cy="82.7" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 175, y 545, x 600, confidence 0.69</title></circle>
<circle cx="525.9" cy="101.3" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 176, y 544, x 602, confidence 0.65</title></circle>
<circle cx="530.0" cy="163.1" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 177, y 544, x 604, confidence 0.49</title></circle>
<circle cx="538.2" cy="175.3" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"><title>slice 179, y 543, x 602, confidence 0.45</title></circle>
<circle cx="88.8" cy="160.5" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 69, y 376, x 157, confidence 0.49</title></circle>
<circle cx="195.0" cy="120.1" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 95, y 522, x 551, confidence 0.60</title></circle>
<circle cx="256.3" cy="122.0" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 110, y 543, x 591, confidence 0.59</title></circle>
<circle cx="476.9" cy="44.3" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 164, y 544, x 602, confidence 0.79</title></circle>
<circle cx="501.4" cy="67.1" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 170, y 545, x 602, confidence 0.73</title></circle>
<circle cx="517.8" cy="77.1" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 174, y 545, x 599, confidence 0.71</title></circle>
<circle cx="534.1" cy="137.4" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 178, y 543, x 603, confidence 0.55</title></circle>
<circle cx="591.3" cy="169.1" r="4.5" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 192, y 328, x 388, confidence 0.47</title></circle>
<circle cx="130" cy="10" r="4.5" fill="var(--blue)"/><text x="140" y="14">kept (8)</text>
<circle cx="222" cy="10" r="3.5" fill="#FFFFFF" stroke="var(--wire)" stroke-width="1.5"/><text x="232" y="14">dropped (19)</text>
<text x="464.9" y="48.4" text-anchor="end" fill="var(--ink)">the answer: slice 164</text>
</svg>
<figcaption>The same 27 boxes after merging. Filled points were kept and hollow points were dropped. Hover over a point for its values.</figcaption>
</figure>

## What I noticed

The merging is weak. The one motor is still four separate points, on slices 164, 170, 174 and 178.

The reason is the size of the threshold next to the length of the run. The motor's boxes cover 19 slices, and each kept point can only remove candidates within 4.8 voxels, which is at most 4 slices up and 4 slices down. The surviving points are 6.1, 5.0 and 6.0 voxels apart, all just over the threshold.

For this pipeline it does not matter. The next step takes only the most confident point, and that is the same point with or without merging.

## What a larger threshold would do

I did not run this on Kaggle. These counts come from running the same function again on the 27 saved boxes.
{: .caution}

| Threshold (voxels) | Points left | Kept on slices |
| ---: | ---: | --- |
| 4.8 | 8 | 164, 170, 174, 95, 110, 178, 69, 192 |
| 10 | 6 | 164, 174, 95, 110, 69, 192 |
| 20 | 5 | 164, 95, 110, 69, 192 |
| 64 | 4 | 164, 95, 69, 192 |

At 20 voxels the motor becomes one point, which is what merging is meant to do. At 64 voxels, the scoring tolerance for this tomogram, the group at slice 110 is also absorbed into the motor: it is 55 voxels from the point on slice 164.

A larger threshold only matters once the pipeline uses more than the top point, for example to count how many separate things were found.

## Cost

Each round compares the kept point with every candidate that is left. In the worst case, where nothing is ever dropped, that is about n² ÷ 2 distance calculations for n candidates. With 27 candidates it takes no time worth measuring. The detector, not this step, is where the seconds go.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Candidate | One point `(z, y, x)` with a confidence, made from one box. |
| Non-maximum suppression (NMS) | Keep the most confident candidate and remove the others that sit on the same spot. |
| Suppress | Remove from the list. |
| Threshold | A limit that a decision depends on. Here: closer than 4.8 voxels means the same spot. |
| IoU | Intersection over union: how much two boxes overlap, from 0 (not at all) to 1 (the same box). |
| Round | One pass of the loop: keep the best candidate left and drop its neighbours. |
| Straight-line distance | The length of a ruler laid from one point to the other, here measured in voxels. |

## Check yourself

<details markdown="1">
<summary>Two candidates are 4 voxels apart, with confidence 0.9 and 0.5. The threshold is 4.8. Which survive?</summary>

Only the one with 0.9. It is taken first, and the other is within 4.8 voxels of it, so it is dropped.

</details>

<details markdown="1">
<summary>The same two candidates are 5 voxels apart. Which survive now?</summary>

Both. 5 is more than 4.8, so the second one is not dropped in round 1. It is kept in round 2.

</details>

<details markdown="1">
<summary>Why must the list be sorted by confidence first?</summary>

So that the candidate kept in each round is the most confident one left. Without sorting, a weak candidate could be taken first and remove a stronger neighbour.

</details>

> **In one line:** keep the most confident point, drop every point within 4.8 voxels of it, and repeat with what is left.

Next: [One answer per tomogram](/roadmap/kaggle/one-answer-per-tomogram/)
