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

Only the ideas that are particular to this competition. Routine work, such as loading the labels and plotting slices, is left out.

### The problem

- **Tomogram as a 3D volume.** Each sample is a cryo-electron tomogram: a 3D image of one bacterium, stored as a stack of a few hundred 2D slices. A motor is one point `(z, y, x)`: the slice number, then the row and the column on that slice.
- **Point detection with a "no motor" answer.** The output is one point per tomogram, or `-1, -1, -1` when there is no motor. Saying "motor" in the wrong place scores the same as missing it.

### The metric

Studied only. I have not written my own scoring function yet.

- **Distance tolerance in ångströms.** A predicted point is correct only if it lies within 1000 Å of the true motor centre. Positions are in voxels, so the tolerance is converted for each tomogram with its voxel spacing (ångströms per voxel). At 15.6 Å per voxel, 1000 Å is about 64 voxels.
- **F-beta with β = 2.** `F2 = 5·TP / (5·TP + 4·FN + FP)`. A missed motor costs four times as much as a false alarm, so recall matters more than precision.

### Validation

- **Folds by tomogram, stratified on motor presence.** The 737 label rows are first reduced to one row per tomogram (648), then split into 5 folds with `StratifiedKFold` on a `has_motor` flag. Splitting by tomogram keeps every slice of a tomogram on the same side of the split, which prevents leakage. Stratifying keeps the share of tomograms with a motor at about 56% in every fold, so each fold's score measures the same thing.
- **One fixed fold file.** The fold numbers are saved once in `folds.csv` and every later model uses that file. A change in score can then only come from the model, and predictions from different models can be combined fairly.

### Inference: a 2D detector on a 3D volume

Run with the host's public YOLOv8 weights (one class, `motor`). I wrote the inference loop; I did not train the model.

- **Slice-by-slice detection.** The detector runs on every slice as an ordinary 2D image. Each box with a confidence of at least 0.45 becomes one 3D candidate: `z` is the slice index, and `y` and `x` are the centre of the box.
- **3D non-maximum suppression by distance.** The candidates are sorted by confidence. The most confident one is kept, and every candidate within 4.8 voxels of it (straight-line distance in 3D) is dropped. This repeats until no candidates are left. On `tomo_00e047`, 27 boxes became 8 points.
- **One answer per tomogram.** A test tomogram holds zero or one motor, so the most confident point that survives is the answer. If no box passes the confidence cut-off, the answer is `-1, -1, -1`.
- **Offline install for a code competition.** Submission notebooks run without internet, so the YOLO package is installed from an attached archive with `pip install --no-index --no-deps --find-links`.

On the three practice tomograms, the empty one came out as "no motor", and the two motors were found 5.5 and 5.9 voxels from their labels. The tolerances for those two were 64 and 76 voxels.
