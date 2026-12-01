---
title: "Tomogram as a 3D volume"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 2
kind: reading
status: done   # later | doing | done
---

## What it is

A tomogram is a 3D image of one bacterium, taken with an electron microscope. In this competition it is stored as a folder of JPEG files, one file per 2D slice. Stacking the slices gives the 3D volume.

A voxel is a 3D pixel: one small cube of the volume with one grey value.

## Example

`tomo_00e047` has shape 300 × 959 × 928. That is 300 slices, each 959 pixels high and 928 pixels wide.

Its motor is at `(169, 546, 603)`. The order is `(z, y, x)`: slice 169, row 546, column 603. It reads like a place in a book: page, line, letter.

## What it changes

- A position always has three numbers, and the first one is the slice number.
- A motor is not on one slice only. In my inference run, the detector found the motor of `tomo_00e047` on several slices between 164 and 179.
