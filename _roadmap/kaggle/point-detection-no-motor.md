---
title: 'Point detection with a "no motor" answer'
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 3
kind: reading
status: done   # later | doing | done
---

## What it is

The task is detection, not classification. For each tomogram the answer is one of two things:

- the centre of the motor, as a point `(z, y, x)`
- "no motor", written as `-1, -1, -1`

The submission file has one row per tomogram, with the columns `tomo_id`, `Motor axis 0`, `Motor axis 1` and `Motor axis 2`.

## Why the place matters

Saying "motor" is not enough. A motor predicted in the wrong place scores the same as a missed motor.

## Example

The motor of `tomo_00e047` is at `(169, 546, 603)`.

- `(170, 550, 600)` is correct. It is a few voxels away.
- `(169, 546, 800)` is wrong. It is about 197 voxels away, far outside the allowed distance.

## Train and test differ

A test tomogram holds zero or one motor. The training set is different: of its 648 tomograms, 286 have no motor, 313 have one, and 49 have more than one (up to 10).
