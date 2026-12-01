---
title: "One answer per tomogram"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 8
kind: exercise
status: done   # later | doing | done
---

## What it is

The rule that turns the points left after 3D non-maximum suppression into the single answer the submission needs.

- A test tomogram holds zero or one motor, so the most confident point is the answer.
- If no box passed the confidence cut-off of 0.45 on any slice, the answer is `-1, -1, -1`.

```python
final = nms_3d(detections, distance_threshold=24 * 0.2)
if not final:
    return -1, -1, -1
best = final[0]
return best["z"], best["y"], best["x"]
```

## Result

The three practice tomograms, checked against their training labels:

| Tomogram | Slices | Prediction (z, y, x) | Label | Distance | Tolerance |
| --- | ---: | --- | --- | ---: | ---: |
| `tomo_003acc` | 500 | -1, -1, -1 | no motor | | |
| `tomo_00e047` | 300 | 164, 544, 602 | 169, 546, 603 | 5.5 voxels | 64 voxels |
| `tomo_01a877` | 300 | 142, 641, 285 | 147, 638, 286 | 5.9 voxels | 76 voxels |

All three are correct. Both motors were predicted 5 slices before the labelled slice.
