---
title: "3D non-maximum suppression by distance"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 7
kind: exercise
status: done   # later | doing | done
---

## What it is

A way to merge candidate points that sit on the same spot. Ordinary non-maximum suppression compares how much two boxes overlap. Here the candidates are points in 3D, so it compares the straight-line distance between them.

## The algorithm

1. Sort the candidates by confidence, highest first.
2. Keep the most confident one.
3. Drop every candidate that is within the distance threshold of it.
4. Repeat from step 2 with what is left, until nothing is left.

```python
def nms_3d(detections, distance_threshold):
    detections = sorted(detections, key=lambda d: d["confidence"], reverse=True)
    kept = []
    while detections:
        best = detections.pop(0)
        kept.append(best)
        detections = [d for d in detections
                      if np.sqrt((d["z"] - best["z"])**2 + (d["y"] - best["y"])**2 + (d["x"] - best["x"])**2) > distance_threshold]
    return kept
```

The threshold is 4.8 voxels (24 × 0.2), which is the host's setting.

## Result

On `tomo_00e047`, 27 boxes became 8 points.

## What I noticed

A threshold of 4.8 voxels is small. The same motor still survives as several points, on slices 164, 170, 174 and 178, because those points are more than 4.8 voxels apart. Picking only the most confident point afterwards deals with this.
