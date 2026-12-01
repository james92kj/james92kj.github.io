---
title: "Slice-by-slice detection with a 2D detector"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 6
kind: exercise
status: done   # later | doing | done
---

## What it is

A way to use an ordinary 2D object detector on a 3D volume. The detector looks at every slice as a separate 2D image. Each box it finds is turned into a 3D candidate point.

I used the host's public YOLOv8 weights, which have one class, `motor`. I wrote the inference loop; I did not train the model.

## How a box becomes a 3D point

For each box with a confidence of at least 0.45:

- `z` is the index of the slice the box was found on
- `y` and `x` are the centre of the box
- the confidence is kept with the point

```python
for (x1, y1, x2, y2), c in zip(result.boxes.xyxy.tolist(), result.boxes.conf.tolist()):
    detections.append({"z": z, "y": round((y1 + y2) / 2), "x": round((x1 + x2) / 2), "confidence": c})
```

## Result

On `tomo_00e047` (300 slices) the detector kept 27 boxes. The run took 13 seconds on a Tesla T4 GPU.

## What it leaves open

The same motor is found on many slices, so 27 boxes are not 27 motors. The next two steps turn them into one answer: 3D non-maximum suppression, then one answer per tomogram.
