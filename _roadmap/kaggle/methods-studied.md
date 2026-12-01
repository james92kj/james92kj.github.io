---
title: "List all the methods studied"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 1
kind: reading
status: done   # later | doing | done
---

## Competition

[BYU: Locating Bacterial Flagellar Motors 2025](https://www.kaggle.com/competitions/byu-locating-bacterial-flagellar-motors-2025)

## Methods studied

Only the ideas that are particular to this competition. Routine work, such as loading the labels and plotting slices, is left out. Each method has its own page under this project.

### The problem

- [Tomogram as a 3D volume](/roadmap/kaggle/tomogram-3d-volume/): a 3D image stored as a stack of 2D slices, with a motor as one point `(z, y, x)`.
- [Point detection with a "no motor" answer](/roadmap/kaggle/point-detection-no-motor/): one point per tomogram, or `-1, -1, -1`.

### The metric

Studied only. I have not written my own scoring function yet.

- [Distance tolerance in ångströms](/roadmap/kaggle/distance-tolerance-angstroms/): a prediction is correct only within 1000 Å of the true centre.
- [F-beta score with β = 2](/roadmap/kaggle/f-beta-score/): a missed motor costs four times as much as a false alarm.

### Inference: a 2D detector on a 3D volume

Run with the host's public YOLOv8 weights (one class, `motor`). I wrote the inference loop; I did not train the model.

- [Slice-by-slice detection with a 2D detector](/roadmap/kaggle/slice-by-slice-detection/): every box becomes one 3D candidate point.
- [3D non-maximum suppression by distance](/roadmap/kaggle/nms-3d-distance/): candidates on the same spot are merged.
- [One answer per tomogram](/roadmap/kaggle/one-answer-per-tomogram/): the most confident point, or "no motor".
- [Offline install for a code competition](/roadmap/kaggle/offline-install/): installing YOLO in a notebook that has no internet.
