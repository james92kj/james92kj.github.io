---
title: "Slice-by-slice detection with a 2D detector"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 6
kind: exercise
status: done   # later | doing | done
article: true
---

A tomogram is 3D, but the easiest detector to start with is 2D. The trick is to run it on every slice as a separate picture and turn each box it draws into a point in 3D.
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
<rect x="174" y="14" width="128" height="54" rx="6" fill="var(--blue-bg)" stroke="var(--blue)" stroke-width="2"/>
<text x="238" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--blue-ink)">27 boxes</text>
<text x="238" y="86" text-anchor="middle">detect on every slice</text>
<line x1="308" y1="41" x2="328" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="328,37 328,45 336,41" fill="var(--wire)"/>
<rect x="338" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="402" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">8 points</text>
<text x="402" y="86" text-anchor="middle">merge close ones</text>
<line x1="472" y1="41" x2="492" y2="41" stroke="var(--wire)" stroke-width="1.5"/>
<polygon points="492,37 492,45 500,41" fill="var(--wire)"/>
<rect x="502" y="14" width="128" height="54" rx="6" fill="var(--surface)" stroke="var(--line2)" stroke-width="1"/>
<text x="566" y="38" text-anchor="middle" font-size="14" font-weight="500" fill="var(--ink)">1 answer</text>
<text x="566" y="86" text-anchor="middle">keep the best</text>
</svg>
<figcaption>The pipeline for one tomogram. This page covers the first arrow.</figcaption>
</figure>

This is the first of three steps that turn a tomogram into one answer. The numbers in the picture are the real ones from `tomo_00e047`.

## The idea

An object detector looks at one picture and draws rectangles, called **boxes**, around the things it was trained to find. It knows nothing about 3D.

So I treat the tomogram as 300 separate pictures:

1. Run the detector on each slice.
2. For each box, remember which slice it came from. That slice number is `z`.
3. Take the centre of the box as `y` and `x`.

Each box is now a candidate point `(z, y, x)` with a confidence.

## The model I borrowed

I did not train this model. It is the competition host's public YOLOv8 detector, attached to my notebook as an input. YOLO is a widely used family of object detectors. This one knows a single kind of thing, called `motor`.

```python
import ultralytics
from ultralytics import YOLO
print("ultralytics", ultralytics.__version__)

model = YOLO(MODEL_PATH)
print(model.names)
```

Output:

```text
ultralytics 8.3.80
{0: 'motor'}
```

`MODEL_PATH` points to a file called `best.pt`. That file holds the **weights**: the numbers the model learned while it was being trained. `YOLO(MODEL_PATH)` builds the model and loads those numbers into it. `model.names` lists the kinds of thing the model can find, and here there is only one.

Two words that are easy to mix up:

- **Training** is teaching a model, by showing it many examples with the right answers.
- **Inference** is using a trained model to make predictions.

On this page I only do inference.

From the host's public notebooks, three facts about how it was trained explain what it does later.

- **The labels are points, but a detector needs boxes.** The host drew a 24 × 24 pixel square around each labelled motor centre.
- **Only slices near the motor were used.** For each motor, the slices from 4 below to 4 above the labelled one, which is 9 slices.
- **The training slices had their contrast stretched** between the 2nd and 98th percentile before they were saved. In plain words: the darkest 2% of the pixels were set to black, the brightest 2% were set to white, and everything between was spread over the full range from black to white. Faint detail is easier to see afterwards.

Getting YOLO to install in a notebook with no internet is its own topic: [Offline install for a code competition](/roadmap/kaggle/offline-install/).

## The practice tomogram

The test folder that a notebook can see holds only 3 practice tomograms. They are copies of training tomograms, so their labels are known and I can check every answer.

```python
import os

DATA = "/kaggle/input/competitions/byu-locating-bacterial-flagellar-motors-2025"
test_dir = f"{DATA}/test"
print(sorted(os.listdir(test_dir)))

tomo_id = "tomo_00e047"
tomo_dir = f"{test_dir}/{tomo_id}"
slice_files = sorted(f for f in os.listdir(tomo_dir) if f.endswith(".jpg"))
print(len(slice_files), slice_files[:2])
```

Output:

```text
['tomo_003acc', 'tomo_00e047', 'tomo_01a877']
300 ['slice_0000.jpg', 'slice_0001.jpg']
```

## One slice: what a box is

First I ran the model on the one slice where I knew the answer. The motor of `tomo_00e047` is at z=169, y=546, x=603.

```python
z = 169
results = model(f"{tomo_dir}/{slice_files[z]}", conf=0.45, verbose=False)

boxes = results[0].boxes
print("boxes found:", len(boxes))
print("corners (x1, y1, x2, y2):", boxes.xyxy)
print("confidence:", boxes.conf)
```

Output:

```text
boxes found: 1
corners (x1, y1, x2, y2): tensor([[590.9124, 533.9350, 613.5953, 556.2093]], device='cuda:0')
confidence: tensor([0.7235], device='cuda:0')
```

Reading the code and the output:

- **`f"{tomo_dir}/{slice_files[z]}"`** builds the path to one file by joining the folder and the file name. With `z = 169` it ends in `slice_0169.jpg`.
- **`verbose=False`** stops the model from printing a line for every picture.
- **`results[0]`** is the result for the first picture. Only one picture was given, so there is only one result.
- **`tensor`** is PyTorch's word for a grid of numbers.
- **`device='cuda:0'`** means the numbers are held on the first GPU. A GPU is a chip that does this kind of calculation much faster than the main processor, the CPU.

A box is five numbers.

| Number | Meaning | Value on slice 169 |
| --- | --- | ---: |
| `x1`, `y1` | Top-left corner, in pixels | 590.9, 533.9 |
| `x2`, `y2` | Bottom-right corner | 613.6, 556.2 |
| confidence | How sure the model is, from 0 to 1 | 0.72 |

Reading them:

- **The centre of the box is the guess.** x = (590.9 + 613.6) ÷ 2 = 602.3 and y = (533.9 + 556.2) ÷ 2 = 545.1. The label says x=603, y=546. That is about one pixel off.
- **The box is about 23 pixels wide.** The model learned to draw squares the size of the 24 × 24 training boxes.
- **`conf=0.45` is the cut-off.** Boxes with a lower confidence are thrown away before I see them. The value is the host's setting.

The same box drawn on the picture:

<figure>
<img src="/assets/img/roadmap/kaggle-byu/slice-169-box.jpg" alt="An enlarged square of slice 169 around the motor. A small yellow square, the model's box, sits on the lower tip of the cell where the motor is." width="597" height="594" loading="lazy">
<figcaption>The 200 × 200 square around the motor on slice 169, enlarged three times. The picture is from my exploration kernel. The yellow square is the model's box. I drew it afterwards from the four corner numbers above; the kernel did not draw it.</figcaption>
</figure>

How the box was placed on this square, step by step:

1. The square was cut from the slice starting at column 603 − 100 = 503 and row 546 − 100 = 446.
2. So the box's left edge is 590.9 − 503 = 87.9 pixels from the left of the square, and its top edge is 533.9 − 446 = 87.9 pixels from the top.
3. Its right edge is 613.6 − 503 = 110.6 and its bottom edge is 556.2 − 446 = 110.2.
4. The centre of the square is at 100, 100, which is the labelled motor. The box runs from about 88 to about 110 in both directions, so the label sits almost exactly in its middle.

The box is small. It covers about 23 of the 200 pixels across this square, and the full slice is 928 pixels wide.

## Every slice: boxes become 3D points

The same call, in a loop over all 300 slices.

```python
import time
CONF = 0.45
BATCH = 16

all_detections = []
t0 = time.time()
for start in range(0, len(slice_files), BATCH):
    paths = [f"{tomo_dir}/{f}" for f in slice_files[start:start + BATCH]]
    results = model(paths, conf=CONF, verbose=False)
    for j, result in enumerate(results):
        z = start + j
        for (x1, y1, x2, y2), c in zip(result.boxes.xyxy.tolist(), result.boxes.conf.tolist()):
            all_detections.append({"z": z, "y": round((y1 + y2) / 2), "x": round((x1 + x2) / 2), "confidence": c})

print(f"{len(slice_files)} slices in {time.time() - t0:.0f} s")
print("boxes kept:", len(all_detections))
```

Output:

```text
300 slices in 13 s
boxes kept: 27
```

Line by line:

- **`BATCH = 16`** gives the model 16 slices in one call. It is faster than one call for each slice, mostly on a GPU.
- **`model(paths, ...)`** returns one result for each path, in the same order.
- **`enumerate(results)`** gives each result together with its position `j` in the batch: 0 for the first, 1 for the second, and so on.
- **`z = start + j`** recovers the slice number. `start` is where the batch begins in the sorted list and `j` is the position inside the batch. This only works because the file list is sorted.
- **`result.boxes.xyxy.tolist()`** is the list of corner coordinates for that slice. Most slices have none, so the inner loop does nothing for them.
- **`.tolist()`** turns a tensor into an ordinary Python list.
- **`zip(...)`** walks through two lists together, so each box's corners come with that box's confidence.
- **`all_detections.append({...})`** adds one small dictionary for each box, with its `z`, `y`, `x` and confidence.
- **`round((y1 + y2) / 2)`** is the centre of the box, rounded to a whole pixel.

## What came out

The model kept 27 boxes on 300 slices. They fall into five groups.

| Slices (`z`) | Position (`y`, `x`) | Boxes | Confidence | What it is |
| --- | --- | ---: | --- | --- |
| 161 to 179 | about (545, 602) | 19 | 0.45 to 0.79 | The real motor |
| 95 to 98 | about (521, 552) | 4 | 0.51 to 0.60 | False alarm |
| 110 to 111 | about (544, 592) | 2 | 0.48 to 0.59 | False alarm |
| 69 | (376, 157) | 1 | 0.49 | False alarm |
| 192 | (328, 388) | 1 | 0.47 | False alarm |

<figure>
<svg viewBox="0 0 640 250" role="img" aria-label="Confidence of each of the 27 boxes against slice number. Nineteen boxes sit in one run from slice 161 to 179 with confidence up to 0.79. Four short groups sit elsewhere with lower confidence." font-family="IBM Plex Mono, ui-monospace, monospace" font-size="12" fill="var(--text2)">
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
<circle cx="88.8" cy="160.5" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 69, y 376, x 157, confidence 0.49</title></circle>
<circle cx="195.0" cy="120.1" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 95, y 522, x 551, confidence 0.60</title></circle>
<circle cx="199.1" cy="135.8" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 96, y 521, x 552, confidence 0.56</title></circle>
<circle cx="203.2" cy="152.8" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 97, y 521, x 553, confidence 0.51</title></circle>
<circle cx="207.3" cy="136.5" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 98, y 521, x 552, confidence 0.55</title></circle>
<circle cx="256.3" cy="122.0" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 110, y 543, x 591, confidence 0.59</title></circle>
<circle cx="260.4" cy="166.6" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 111, y 545, x 594, confidence 0.48</title></circle>
<circle cx="464.7" cy="175.7" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 161, y 544, x 603, confidence 0.45</title></circle>
<circle cx="468.7" cy="99.0" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 162, y 544, x 602, confidence 0.65</title></circle>
<circle cx="472.8" cy="52.9" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 163, y 544, x 602, confidence 0.77</title></circle>
<circle cx="476.9" cy="44.3" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 164, y 544, x 602, confidence 0.79</title></circle>
<circle cx="481.0" cy="49.2" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 165, y 544, x 602, confidence 0.78</title></circle>
<circle cx="485.1" cy="54.9" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 166, y 544, x 601, confidence 0.77</title></circle>
<circle cx="489.2" cy="58.0" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 167, y 545, x 602, confidence 0.76</title></circle>
<circle cx="493.3" cy="66.4" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 168, y 545, x 602, confidence 0.74</title></circle>
<circle cx="497.3" cy="70.9" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 169, y 545, x 602, confidence 0.72</title></circle>
<circle cx="501.4" cy="67.1" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 170, y 545, x 602, confidence 0.73</title></circle>
<circle cx="505.5" cy="70.3" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 171, y 545, x 601, confidence 0.73</title></circle>
<circle cx="509.6" cy="72.9" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 172, y 546, x 599, confidence 0.72</title></circle>
<circle cx="513.7" cy="68.3" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 173, y 545, x 599, confidence 0.73</title></circle>
<circle cx="517.8" cy="77.1" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 174, y 545, x 599, confidence 0.71</title></circle>
<circle cx="521.9" cy="82.7" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 175, y 545, x 600, confidence 0.69</title></circle>
<circle cx="525.9" cy="101.3" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 176, y 544, x 602, confidence 0.65</title></circle>
<circle cx="530.0" cy="163.1" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 177, y 544, x 604, confidence 0.49</title></circle>
<circle cx="534.1" cy="137.4" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 178, y 543, x 603, confidence 0.55</title></circle>
<circle cx="538.2" cy="175.3" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 179, y 543, x 602, confidence 0.45</title></circle>
<circle cx="591.3" cy="169.1" r="4" fill="var(--blue)" stroke="#FFFFFF" stroke-width="2" paint-order="stroke"><title>slice 192, y 328, x 388, confidence 0.47</title></circle>
<text x="546.4" y="80.0" fill="var(--ink)">the motor</text>
<text x="546.4" y="95.0">19 boxes</text>
<text x="201.1" y="103.2" text-anchor="middle">4 boxes</text>
<text x="258.3" y="105.1" text-anchor="middle">2 boxes</text>
<text x="88.8" y="143.8" text-anchor="middle">1 box</text>
<text x="591.3" y="151.5" text-anchor="middle">1 box</text>
</svg>
<figcaption>The 27 boxes kept on tomo_00e047, by slice and confidence. Slices before 60 and after 200 had no boxes. Hover over a point for its values.</figcaption>
</figure>

## Reading the result

- **A real motor gives a long run of boxes with high confidence.** 19 slices in a row, 13 of them above 0.69.
- **False alarms are short and weaker.** One to four slices, and never above 0.60.
- **The pictures agree.** The seven squares on the [tomogram page](/roadmap/kaggle/tomogram-3d-volume/#a-motor-spans-many-slices) show the same motor by eye: clear around slice 169 and gone 40 slices away.
- **The model fires on more slices than it was trained on.** It learned from 9 slices around each motor and found this one on 19.
- **The most confident slice is not the labelled one.** The peak is at slice 164, with 0.79. The label says 169, where the confidence is 0.72. The gap is 5 slices, far inside the allowed error of 64 voxels.

## The confidence cut-off

`conf=0.45` decides how many boxes survive.

- **Lower it** and more boxes are kept: fewer missed motors, more false alarms.
- **Raise it** and fewer are kept: fewer false alarms, more misses.

A cut-off like this is also called a **threshold**. It is a setting I choose, not something the model learned.

The [F2 score](/roadmap/kaggle/f-beta-score/) punishes a miss four times as hard as a false alarm, so this number is worth tuning. I have used the host's value and have not tuned it yet. Tuning it needs a local score first.

## Limits of this method

- **The model never sees depth.** It looks at one slice and knows nothing about the slices above and below. A blob that looks like a motor on one slice gets a box even if it vanishes on the next.
- **It costs one model pass for every slice.** A 300-slice tomogram took 13 seconds on a Tesla T4 GPU and 60 seconds on CPU.
- **27 boxes are not 27 motors.** The same motor appears 19 times. Turning the boxes into one answer is the job of the next two steps.

Not tested: the training slices had their contrast stretched, and inference reads the JPEG files as they are, both in the host's notebook and in mine. I do not know yet whether that difference costs anything.
{: .caution}

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Object detector | A model that looks at one picture and draws boxes around the things it was trained to find. |
| Box | A rectangle the model draws, given by its top-left and bottom-right corners. |
| Confidence | The model's own score, from 0 to 1, for how sure it is of a box. |
| Cut-off (threshold) | The confidence below which a box is thrown away. Here it is 0.45. |
| Weights | The numbers a model learned in training, saved in a file such as `best.pt`. |
| Training | Teaching a model with examples that have the right answers. |
| Inference | Using a trained model to make predictions. |
| Batch | A group of pictures given to the model in one call. Here it is 16. |
| GPU | A chip that runs models much faster than the main processor (CPU). |
| Tensor | PyTorch's word for a grid of numbers. |
| False alarm | A box where there is no motor. |
| Candidate | One point `(z, y, x)` with a confidence, made from one box. |

## Check yourself

<details markdown="1">
<summary>The model returns a box with corners (x1, y1) = (100, 200) and (x2, y2) = (124, 224). What (y, x) do I record?</summary>

`(212, 112)`. `y` is (200 + 224) ÷ 2 = 212 and `x` is (100 + 124) ÷ 2 = 112. The corners come with `x` first, and the point is stored with `y` first.

</details>

<details markdown="1">
<summary>Why does one motor produce 19 boxes?</summary>

A motor is a 3D object that spans many slices. The detector looks at each slice by itself, so it finds the motor again on every slice where it is visible.

</details>

<details markdown="1">
<summary>What would change if the cut-off were lowered from 0.45 to 0.30?</summary>

More boxes would be kept. Weak motors that are missed now might be found, and there would be more false alarms. Since a miss costs four times as much as a false alarm, it could raise the score, but only a validation run can tell.

</details>

> **In one line:** run a 2D detector on every slice; the slice number is `z`, the centre of the box is `(y, x)`, and the confidence says how sure it is.

Next: [3D non-maximum suppression by distance](/roadmap/kaggle/nms-3d-distance/)
