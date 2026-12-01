---
title: "Distance tolerance in ångströms"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 4
kind: reading
status: done   # later | doing | done
---

Studied only. I have not written my own scoring function yet.

## What it is

A predicted point is correct only if it lies within 1000 Å of the true motor centre.

An ångström (Å) is a unit of length: 0.1 nanometre. The model predicts positions in voxels, so the limit has to be converted. The voxel spacing of a tomogram is the number of ångströms that one voxel covers.

```
real distance (Å) = distance in voxels × voxel spacing
```

## Example

| Voxel spacing | Allowed error in voxels (1000 / spacing) |
| ---: | ---: |
| 6.5 Å | 154 |
| 13.1 Å | 76 |
| 15.6 Å | 64 |
| 19.7 Å | 51 |

## Why ångströms and not voxels

The tomograms were taken at different zoom levels, so one voxel is a different real distance in each. A limit in ångströms is equally strict for every tomogram.

It works like the scale on a map. "Within 10 km" is 10 cm on one map and 2 cm on another.
