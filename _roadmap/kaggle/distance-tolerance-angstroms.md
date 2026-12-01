---
title: "Distance tolerance in ångströms"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 4
kind: reading
status: done   # later | doing | done
article: true
---

A predicted point is correct only if it lies within 1000 Å of the true motor. The model works in voxels, so this limit has to be converted for every tomogram, and the conversion is different for each one.
{: .lead}

Studied only. The snippets below check the arithmetic. My own scoring function, which matches predictions to labels and counts hits, is not written yet.
{: .caution}

* TOC
{:toc}

## The rule

Take the straight-line distance in 3D between the predicted point and the true motor centre. If it is 1000 Å or less, the prediction is a hit. If it is more, the prediction is scored as a miss.

The competition writes the limit as τ, the Greek letter tau. That is why the code below calls it `tau`. A limit like this, which says how much error is allowed, is called a **tolerance**.

Two things in that rule need explaining: the ångström, and how a distance in voxels becomes a distance in ångströms.

## What an ångström is

An ångström, written Å, is a unit of length for very small things. 1 Å is one ten-billionth of a metre, or 0.1 nanometre. It is only a unit, the same way a kilometre is only a unit.

| Thing | Size in Å |
| --- | ---: |
| One atom | about 1 |
| The tolerance in this competition | 1,000 |
| A bacterium (width) | about 10,000 |
| A human hair (width) | about 800,000 |
| One millimetre | 10,000,000 |

So 1000 Å is about one tenth of the width of a bacterium.

## Voxel spacing: the scale of the map

The array shape counts voxels. It says nothing about how big the bacterium really is. The link between the two is the `Voxel spacing` column: the real length of one voxel, in ångströms.

A spacing of 15.6 means each voxel is a tiny cube 15.6 Å long on each side. Moving one voxel in any direction moves 15.6 Å inside the real bacterium.

```text
real distance (Å) = distance in voxels × voxel spacing
```

It works like the scale printed on a map. On one map 1 cm is 1 km, and on a more zoomed-out map 1 cm is 5 km. A distance in centimetres means nothing until you know the scale. A distance in voxels means nothing until you know the voxel spacing.

For `tomo_00e047`, with shape 300 × 959 × 928 and spacing 15.6:

| Direction | Voxels | Real size |
| --- | ---: | ---: |
| Depth (`z`) | 300 | 4,680 Å |
| Height (`y`) | 959 | 14,960 Å |
| Width (`x`) | 928 | 14,477 Å |

A bacterium about 10,000 Å wide fits inside.

## From ångströms to voxels

The limit in voxels is 1000 divided by the spacing.

```python
def tolerance_in_voxels(voxel_spacing, tau=1000.0):
    return tau / voxel_spacing

print(round(tolerance_in_voxels(15.6), 1))   # 64.1
```

`tau=1000.0` in the first line is a default value. If the function is called without a second number, it uses 1000.

The training tomograms come in ten different spacings. This builds the full table from the label file.

```python
tomos = labels.drop_duplicates("tomo_id")

table = tomos["Voxel spacing"].value_counts().sort_index().to_frame("tomograms")
table["tolerance_voxels"] = (1000 / table.index).round().astype(int)
print(table)
```

Output:

```text
               tomograms  tolerance_voxels
Voxel spacing                             
6.5                    3               154
13.1                 263                76
13.2                   2                76
13.3                  18                75
15.6                 171                64
16.1                  40                62
16.8                  85                60
19.2                   7                52
19.3                  10                52
19.7                  49                51
```

Reading the output: the first column is the voxel spacing, the second is how many tomograms have that spacing, and the third is the allowed error in voxels. For example, 263 tomograms have a spacing of 13.1 Å, and for them a prediction may be up to 76 voxels from the motor.

Apart from three very zoomed-in tomograms, the allowed error is between 51 and 76 voxels. That is a generous target. The motor has to be found roughly, not to the exact voxel.

## Is a prediction a hit?

```python
import numpy as np

def is_hit(pred, truth, voxel_spacing, tau=1000.0):
    distance_voxels = np.linalg.norm(np.array(pred, dtype=float) - np.array(truth, dtype=float))
    return distance_voxels * voxel_spacing <= tau
```

The function works in four small steps:

1. **Subtract the two points.** This gives how far apart they are along `z`, along `y` and along `x`.
2. **Square each of the three differences and add them up.**
3. **Take the square root.** Steps 2 and 3 together are what `np.linalg.norm` does. The result is the straight-line distance in voxels.
4. **Multiply by the voxel spacing** to get ångströms, and compare with 1000.

The straight-line distance is the length of a ruler laid from one point to the other. It is also called the Euclidean distance.

**My own prediction.** For `tomo_00e047` the pipeline answered `(164, 544, 602)` and the label is `(169, 546, 603)`.

```python
print(is_hit((164, 544, 602), (169, 546, 603), voxel_spacing=15.6))   # True
```

The two points differ by 5 slices, 2 rows and 1 column. The distance is √(5² + 2² + 1²) = √(25 + 4 + 1) = √30 ≈ 5.5 voxels. In real length that is 5.5 × 15.6 ≈ 85 Å, far inside the limit of 1000 Å.

**A point in the wrong place.** `(169, 546, 800)` is on the right slice and the right row, but 197 voxels away along `x`. That is 197 × 15.6 ≈ 3,073 Å, so it is a miss.

```python
print(is_hit((169, 546, 800), (169, 546, 603), voxel_spacing=15.6))   # False
```

<figure>
<svg viewBox="0 0 640 240" role="img" aria-label="A circle of radius 64 voxels around the true motor. The prediction 5.5 voxels away is inside it. A point 197 voxels away is far outside." font-family="IBM Plex Mono, ui-monospace, monospace" font-size="12" fill="var(--text2)">
<circle cx="170" cy="120" r="64" fill="var(--blue-bg)" stroke="var(--blue)" stroke-width="1.5"/>
<line x1="170" y1="120" x2="170" y2="56" stroke="var(--blue)" stroke-width="1"/>
<text x="96" y="66" text-anchor="end" fill="var(--blue-ink)">radius</text>
<text x="96" y="82" text-anchor="end" fill="var(--blue-ink)">64 voxels</text>
<text x="96" y="98" text-anchor="end" fill="var(--blue-ink)">= 1000 Å</text>
<line x1="175.5" y1="120" x2="367" y2="120" stroke="var(--line2)" stroke-width="1"/>
<circle cx="170" cy="120" r="4" fill="var(--ink)"/>
<circle cx="175.5" cy="120" r="3" fill="#FFFFFF" stroke="var(--ink)" stroke-width="1.5"/>
<circle cx="367" cy="120" r="4" fill="#FFFFFF" stroke="var(--ink)" stroke-width="1.5"/>
<text x="112" y="206">true motor (169, 546, 603)</text>
<text x="112" y="222">and my prediction, 5.5 voxels away: hit</text>
<text x="367" y="106" text-anchor="middle" fill="var(--ink)">(169, 546, 800)</text>
<text x="367" y="142" text-anchor="middle">197 voxels away: miss</text>
<text x="440" y="206">drawn to scale,</text>
<text x="440" y="222">1 unit = 1 voxel</text>
</svg>
<figcaption>The tolerance for tomo_00e047 as a circle of radius 64 voxels. It is really a sphere, because the distance is measured in 3D.</figcaption>
</figure>

## The same voxel distance can be a hit or a miss

Take two tomograms. In both, the predicted point is 60 voxels from the motor.

| Voxel spacing | Real distance | Result |
| ---: | ---: | --- |
| 13.1 Å | 60 × 13.1 = 786 Å | Hit |
| 19.7 Å | 60 × 19.7 = 1,182 Å | Miss |

```python
print(is_hit((0, 0, 0), (60, 0, 0), voxel_spacing=13.1))   # True
print(is_hit((0, 0, 0), (60, 0, 0), voxel_spacing=19.7))   # False
```

The second tomogram is more zoomed out. Each voxel covers more of the bacterium, so 60 voxels is a longer real distance.

## Why the limit is not given in voxels

The tomograms were taken at different zoom levels. A fixed number of voxels would be strict for one tomogram and loose for another. A fixed real distance is equally strict for all of them.

## What it means for the model

- **Rough is enough.** An error of 5 slices in `z` costs nothing when the limit is 64 voxels.
- **The spacing of a test tomogram is not needed to predict.** The model answers in voxels, and the scoring does the conversion.
- **A local score needs the spacing.** My own scoring function will have to read `Voxel spacing` for each tomogram to decide hit or miss.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Ångström (Å) | A unit of length for very small things. 10 Å is 1 nanometre. |
| Voxel | A 3D pixel: one small cube of the scan. |
| Voxel spacing | The real length of one voxel, in ångströms. It is the scale of the scan. |
| Tolerance | How much error is allowed. Here it is 1000 Å. |
| τ (tau) | The competition's symbol for the tolerance. |
| Straight-line distance | The length of a ruler laid from one point to the other. Also called Euclidean distance. |
| Hit | A prediction within the tolerance of the true motor. |
| Miss | A prediction outside the tolerance, or no prediction, when there is a motor. |

## Check yourself

<details markdown="1">
<summary>A tomogram has voxel spacing 19.7 Å. Your point is 55 voxels from the true motor. Hit or miss?</summary>

Miss. 55 × 19.7 = 1,083.5 Å, which is over 1000 Å. The limit for this spacing is 51 voxels.

</details>

<details markdown="1">
<summary>Why is the tolerance given in ångströms and not in voxels?</summary>

Because one voxel covers a different real distance in each tomogram. A limit in ångströms is equally strict for every tomogram; a limit in voxels would not be.

</details>

<details markdown="1">
<summary>A tomogram has shape (500, 1912, 1847) and spacing 6.5 Å. How many voxels of error are allowed?</summary>

1000 ÷ 6.5 ≈ 154 voxels. The shape does not enter into it; only the spacing does.

</details>

> **In one line:** land within 1000 Å of the motor, which is 1000 ÷ voxel spacing in voxels: about 64 for a spacing of 15.6.

Next: [F-beta score with β = 2](/roadmap/kaggle/f-beta-score/)
