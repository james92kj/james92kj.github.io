---
title: "Offline install for a code competition"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 9
kind: exercise
status: done   # later | doing | done
---

## The problem

This is a code competition. A submission is a notebook that Kaggle runs again on the hidden test set, with the internet turned off. So `pip install ultralytics` fails in the run that is scored.

## The method

1. Attach a notebook whose output holds the package files as an archive. I used the host's public one.
2. Unpack the archive and install from the local folder.

```
!tar xfz {PKG}/archive.tar.gz
!pip install --no-index --no-deps --find-links=./packages ultralytics ultralytics-thop -q
```

- `--no-index` tells pip not to look on the internet.
- `--find-links=./packages` tells pip where the package files are.
- `--no-deps` installs only the YOLO package and keeps Kaggle's own numpy and torch.

## Why `--no-deps` was needed

The archive was built in March 2025 and asks for an older numpy than Kaggle now ships. With `--no-deps`, pip ignores that requirement and the package uses the numpy that is already there.

## Result

ultralytics 8.3.80 ran with Kaggle's numpy 2.1.3 and torch 2.11, on both CPU and GPU.
