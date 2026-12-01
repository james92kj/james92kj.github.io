---
title: "Tomogram as a 3D volume"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 2
kind: reading
status: done   # later | doing | done
article: true
---

Before any model, I had to understand what one sample is. A tomogram is a 3D image stored as a folder of 2D pictures, and every position in it is three numbers in the order `(z, y, x)`.
{: .lead}

* TOC
{:toc}

## What a tomogram is

A tomogram is a 3D scan of one bacterium, taken with an electron microscope. The method is called cryo-electron tomography.

In this competition a tomogram is not one file. It is a folder of flat grey pictures called **slices**: `slice_0000.jpg`, `slice_0001.jpg`, and so on. Stack the slices like the pages of a book and you get the 3D block back.

A picture is a grid of small squares called pixels. A tomogram is a grid of small cubes. One cube is a **voxel**: a 3D pixel with one grey value.

<figure>
<svg viewBox="0 0 640 230" role="img" aria-label="A stack of slices with the three axes z, y and x. The motor shows up on a few neighbouring slices." font-family="IBM Plex Mono, ui-monospace, monospace" font-size="12" fill="var(--text2)">
<g fill="var(--surface)" stroke="var(--line2)" stroke-width="1.5">
<polygon points="60,150 300,150 360,200 120,200"/>
<polygon points="60,125 300,125 360,175 120,175"/>
<polygon points="60,100 300,100 360,150 120,150"/>
<polygon points="60,75 300,75 360,125 120,125"/>
<polygon points="60,50 300,50 360,100 120,100"/>
</g>
<g fill="var(--blue)"><circle cx="230" cy="150" r="4"/><circle cx="230" cy="125" r="6"/><circle cx="230" cy="100" r="4"/></g>
<line x1="40" y1="50" x2="40" y2="165" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="36,165 44,165 40,175" fill="var(--wire)"/>
<text x="18" y="115">z</text>
<text x="140" y="40">x (column) →</text>
<text x="366" y="150">y (row)</text>
<text x="420" y="70" fill="var(--ink)">z = which slice</text>
<text x="420" y="90" fill="var(--ink)">y = row in the slice</text>
<text x="420" y="110" fill="var(--ink)">x = column in the slice</text>
<circle cx="426" cy="156" r="5" fill="var(--blue)"/>
<text x="440" y="160">the motor, seen on</text>
<text x="440" y="176">several slices in a row</text>
</svg>
<figcaption>A tomogram is a stack of slices. A motor is a small 3D object, so it shows up on several neighbouring slices.</figcaption>
</figure>

## The folder on disk

The first thing I ran was a listing of one tomogram's folder.

```python
import os

DATA = "/kaggle/input/competitions/byu-locating-bacterial-flagellar-motors-2025"

tomo_dir = os.path.join(DATA, "train", "tomo_00e047")
files = sorted(os.listdir(tomo_dir))

print(len(files))
print(files[:3], files[-3:])
```

Output:

```text
300
['slice_0000.jpg', 'slice_0001.jpg', 'slice_0002.jpg'] ['slice_0297.jpg', 'slice_0298.jpg', 'slice_0299.jpg']
```

Two details matter here.

- **`sorted` is needed.** `os.listdir` returns the names in no particular order. The names are padded with zeros, so sorting them as text puts them in slice order.
- **The position in the sorted list is `z`.** `files[169]` is `slice_0169.jpg`. The whole inference loop later relies on this.

Why the zeros in the names matter: text is sorted one character at a time, not by its value as a number. Without the zeros, `slice_10.jpg` would come before `slice_2.jpg`, because the character `1` comes before the character `2`. With four digits in every name, `slice_0002.jpg` comes before `slice_0010.jpg`, which is the right order.

## One slice is one grey image

```python
from PIL import Image

z = 169
img = Image.open(os.path.join(tomo_dir, f"slice_{z:04d}.jpg"))
print(img.size, img.mode)
```

Output:

```text
(928, 959) L
```

Mode `L` means a grey image with one number from 0 to 255 for each pixel. There is no colour.

0 is black, 255 is white, and the numbers between are shades of grey.

In the file name, `{z:04d}` writes the number `z` with four digits and fills the front with zeros. So 169 becomes `0169`, and the name is `slice_0169.jpg`.

`PIL` is the Python library that opens picture files. `Image.open` reads the file, `img.size` is the size of the picture, and `img.mode` says what kind of picture it is.

## The three axes and their order

The label file gives the shape of every tomogram and the position of its motor. This is the row for the same tomogram.

```python
import pandas as pd

labels = pd.read_csv(f"{DATA}/train_labels.csv")
row = labels[labels.tomo_id == "tomo_00e047"].iloc[0]

print(row["Motor axis 0"], row["Motor axis 1"], row["Motor axis 2"])
print(row["Array shape (axis 0)"], row["Array shape (axis 1)"], row["Array shape (axis 2)"])
```

Output:

```text
169.0 546.0 603.0
300 959 928
```

Reading the code: `labels[labels.tomo_id == "tomo_00e047"]` keeps only the rows for this tomogram, and `.iloc[0]` takes the first of them. The position prints as `169.0`, with a decimal point, because pandas stores those columns as decimal numbers. The value is still the whole number 169.

An **axis** is one of the directions of the block. A 3D block has three, numbered 0, 1 and 2.

| Axis | Name | Size here | In a book | In the scan |
| --- | --- | ---: | --- | --- |
| axis 0 | `z` | 300 | 300 pages | 300 slices, `slice_0000` to `slice_0299` |
| axis 1 | `y` | 959 | 959 lines on a page | each slice is 959 pixels high |
| axis 2 | `x` | 928 | 928 letters on a line | each slice is 928 pixels wide |

So the motor at `(169, 546, 603)` is on page 169, line 546, letter 603. The order is always `(z, y, x)`: slice first, then row, then column.

In total this tomogram has 300 × 959 × 928 voxels, which is about 267 million.

## The whole block as one array

My kernels read one slice at a time and never build the full block. When a model needs the whole volume, the slices can be stacked into one NumPy array.

```python
import numpy as np

volume = np.stack([np.array(Image.open(os.path.join(tomo_dir, f))) for f in files])
print(volume.shape, volume.dtype)   # (300, 959, 928) uint8 for tomo_00e047

value = volume[169, 546, 603]        # the voxel at the labelled motor centre
```

Step by step:

- **`np.array(Image.open(...))`** turns one slice into a grid of numbers with 959 rows and 928 columns. NumPy is the Python library for grids of numbers, which it calls arrays.
- **`np.stack([...])`** puts the 300 grids on top of each other. That adds a new first direction, which is `z`.
- **`volume.shape`** is the size of the block along each axis: `(300, 959, 928)`.
- **`uint8`** is the kind of number stored: a whole number from 0 to 255 that takes one byte of memory.

The array is indexed the same way as the label: `volume[z, y, x]`.

The memory needed is one byte for each voxel: 300 × 959 × 928 = 266,985,600 bytes, which is about 267 MB. A tomogram with 800 slices of the same size would need about 712 MB.

This snippet is not part of my kernel. It was checked on a small stack of made-up images, not on the real tomogram.
{: .caution}

## Three places where the order trips you up

The label and the array use `(z, y, x)`. Most picture tools use `x` first. I hit this three times in one notebook.

**1. PIL reports width before height.** `img.size` printed `(928, 959)`, which is `(x, y)`. The same slice as a NumPy array has shape `(959, 928)`, which is `(y, x)`.

**2. Matplotlib plots `x` before `y`.** To circle the motor on its slice, the label's third number goes first.

```python
import matplotlib.pyplot as plt

z, y, x = 169, 546, 603

plt.figure(figsize=(8, 8))
plt.imshow(img, cmap="gray")
plt.scatter([x], [y], s=300, facecolors="none", edgecolors="red")
plt.title(f"tomo_00e047, slice {z}")
plt.show()
```

**3. PIL crops with `(left, upper, right, lower)`.** That is `x` first again.

```python
half = 100
crop = img.crop((x - half, y - half, x + half, y + half))   # a 200 x 200 square around the motor
```

## A motor spans many slices

A motor is a small 3D object, so it is not on one slice only. To see this I cut the same 200 × 200 square from slices below and above the labelled one.

```python
offsets = [-40, -20, -10, 0, 10, 20, 40]

fig, axes = plt.subplots(1, len(offsets), figsize=(21, 3.5))
for ax, dz in zip(axes, offsets):
    s = Image.open(os.path.join(tomo_dir, f"slice_{z + dz:04d}.jpg"))
    crop = s.crop((x - half, y - half, x + half, y + half))
    ax.imshow(crop, cmap="gray")
    ax.set_title(f"slice {z + dz} ({dz:+d})")
    ax.axis("off")
plt.show()
```

The motor is clear near the labelled slice and fades away from it. The detector later confirmed this with numbers: it found this motor on 19 slices in a row, from slice 161 to slice 179. That run is the subject of [slice-by-slice detection](/roadmap/kaggle/slice-by-slice-detection/).

## Sizes differ between tomograms

Not every tomogram is 300 slices. This counts the tomograms by their number of slices.

```python
tomos = labels.drop_duplicates("tomo_id")
print(tomos["Array shape (axis 0)"].value_counts().sort_index())
```

Output:

```text
Array shape (axis 0)
300    428
400      1
494      1
500    113
600      3
800    102
Name: count, dtype: int64
```

Slice height runs from 924 to 1912 pixels and slice width from 924 to 1847. So code must never assume a fixed shape. It should read the number of slices from the folder and the size from the image.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Tomogram | A 3D scan of one bacterium, stored as a stack of slices. |
| Slice | One flat grey picture from the stack. Its number is `z`. |
| Pixel | One small square of a picture, with one grey value. |
| Voxel | A 3D pixel: one small cube of the scan, with one grey value. |
| Axis | One of the three directions of the block: 0 is `z`, 1 is `y`, 2 is `x`. |
| Shape | The size of the block along each axis, counted in voxels. |
| Array | A grid of numbers in NumPy. A slice is a 2D array and a tomogram is a 3D array. |
| `uint8` | A whole number from 0 to 255 that takes one byte. |
| Label | The known correct answer for a training tomogram: where its motor is. |

## Check yourself

<details markdown="1">
<summary>A tomogram has shape (500, 1912, 1847). How many slices does it have, and what is the last file called?</summary>

500 slices. The numbering starts at 0, so the last file is `slice_0499.jpg`.

</details>

<details markdown="1">
<summary>The label says (169, 546, 603). Which number goes first in <code>plt.scatter</code>?</summary>

603. Matplotlib takes `x` first, so the call is `plt.scatter([603], [546])` on slice 169.

</details>

<details markdown="1">
<summary><code>img.size</code> prints (928, 959). What is the shape of that slice as a NumPy array?</summary>

`(959, 928)`. PIL gives `(width, height)`. NumPy gives `(rows, columns)`, which is `(height, width)`.

</details>

> **In one line:** a tomogram is a stack of grey slices, and a position in it is always `(z, y, x)`: slice, row, column.

Next: [Point detection with a "no motor" answer](/roadmap/kaggle/point-detection-no-motor/)
