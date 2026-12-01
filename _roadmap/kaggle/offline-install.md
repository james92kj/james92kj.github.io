---
title: "Offline install for a code competition"
subject: kaggle
stage: "BYU: Locating Bacterial Flagellar Motors 2025"
order: 9
kind: exercise
status: done   # later | doing | done
article: true
---

In this competition the scored run has no internet, so `pip install ultralytics` fails exactly when it matters. The package has to arrive as an attached file and be installed from disk.
{: .lead}

* TOC
{:toc}

## The rule that causes the problem

This is a **code competition**. I do not upload answers. I upload a notebook, and Kaggle runs it.

1. My notebook reads the test folder and writes `submission.csv`.
2. In my own runs the test folder holds 3 practice tomograms.
3. When I submit, Kaggle runs the notebook again by itself, with the hidden test set of about 900 tomograms swapped in.
4. The score comes from that hidden run.

The hidden run has two limits that shape everything: **no internet**, and **12 hours** in total. Anything the notebook needs, a library or a trained model, must be attached to it beforehand as an input.

## The notebook settings

These are the main settings of my inference kernel, from its `kernel-metadata.json` (empty fields left out).

```json
{
  "id": "james92kj/byu-rung2-inference",
  "title": "BYU Rung2 Inference",
  "code_file": "rung2_inference.ipynb",
  "language": "python",
  "kernel_type": "notebook",
  "is_private": "true",
  "enable_gpu": "true",
  "enable_internet": "false",
  "competition_sources": [
    "byu-locating-bacterial-flagellar-motors-2025"
  ],
  "kernel_sources": [
    "andrewjdarley/ultralytics-for-offline-install",
    "andrewjdarley/train-yolo"
  ]
}
```

- **`enable_internet: false`** makes my own runs behave like the scored run. If the install works here, it works there.
- **`competition_sources`** attaches the competition data.
- **`kernel_sources`** attaches the output of two public notebooks by the host. The first holds the YOLO package as an archive. The second holds the trained weights.

## Where attached inputs appear

Everything attached shows up as a folder under `/kaggle/input`. The first cell of the notebook lists what is there, two levels deep.

```python
import os

for name in sorted(os.listdir("/kaggle/input")):
    path = os.path.join("/kaggle/input", name)
    print(path, "->", sorted(os.listdir(path))[:10])
    for sub in sorted(os.listdir(path))[:10]:
        p2 = os.path.join(path, sub)
        if os.path.isdir(p2):
            print("   ", p2, "->", sorted(os.listdir(p2))[:10])
```

Output:

```text
/kaggle/input/competitions -> ['byu-locating-bacterial-flagellar-motors-2025']
    /kaggle/input/competitions/byu-locating-bacterial-flagellar-motors-2025 -> ['sample_submission.csv', 'test', 'train', 'train_labels.csv']
/kaggle/input/notebooks -> ['andrewjdarley']
    /kaggle/input/notebooks/andrewjdarley -> ['train-yolo', 'ultralytics-for-offline-install']
```

| What is attached | Where it appears |
| --- | --- |
| Competition data | `/kaggle/input/competitions/<competition>/` |
| Another notebook's output | `/kaggle/input/notebooks/<owner>/<notebook>/` |

Public notebooks from 2025 use an older path without the `competitions` folder. That path does not exist any more, which is why I list the folders and do not copy paths from old notebooks.

## Finding the two files

I need the package archive and the weights file. This cell searches for them by name and skips the large competition folder.

```python
PKG = MODEL_PATH = None
for root, dirs, files in os.walk("/kaggle/input"):
    if "byu-locating-bacterial-flagellar-motors-2025" in root:
        dirs[:] = []
        continue
    if "archive.tar.gz" in files:
        PKG = root
    if "best.pt" in files:
        MODEL_PATH = os.path.join(root, "best.pt")
print("PKG        =", PKG)
print("MODEL_PATH =", MODEL_PATH)
```

Output:

```text
PKG        = /kaggle/input/notebooks/andrewjdarley/ultralytics-for-offline-install
MODEL_PATH = /kaggle/input/notebooks/andrewjdarley/train-yolo/yolo_weights/motor_detector/weights/best.pt
```

`os.walk` visits a folder and every folder inside it, one after another. On each visit it gives three things: the path of the folder it is in (`root`), the folders inside it (`dirs`) and the files inside it (`files`).

`dirs[:] = []` tells `os.walk` not to go any deeper from the current folder. Without it, the search would walk through every slice of every tomogram.

## Installing without internet

```python
!tar xfz {PKG}/archive.tar.gz
!ls ./packages | head -40
!pip install --no-index --no-deps --find-links=./packages ultralytics ultralytics-thop -q
!rm -rf ./packages
```

A line that starts with `!` is not Python. The notebook hands it to the computer's command line. Inside such a line, `{PKG}` is replaced by the value of the Python variable `PKG`.

| Part | What it does |
| --- | --- |
| `tar xfz ... archive.tar.gz` | Unpacks the archive into a local `packages` folder. `x` means extract, `f` means from this file, `z` means the file is compressed |
| `ls ./packages` with `head -40` | Lists the first 40 files that were unpacked |
| `pip install ... ultralytics ultralytics-thop` | Installs these two packages |
| `--no-index` | Tells pip not to look on the internet at all |
| `--find-links=./packages` | Tells pip to look for package files in this folder |
| `--no-deps` | Installs only the packages named, not the other packages they ask for |
| `-q` | Quiet: prints less while installing |
| `rm -rf ./packages` | Removes the unpacked files so they do not end up in the notebook's output |

## Why `--no-deps` was needed

The listing of the `packages` folder shows the reason. Three of its lines:

```text
numpy-2.1.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
pandas-2.2.3-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
scipy-1.15.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
```

Two words first. A `.whl` file, called a **wheel**, is a package that is ready to install. A **dependency** is another package that a package needs in order to work. `ultralytics` has many: numpy, torch, pandas and others. Normally pip installs the dependencies too.

The archive was built in March 2025. `cp310` in a file name means the file was built for Python 3.10. Kaggle now runs a newer Python with newer libraries:

```python
import numpy, torch, sys
print(sys.version.split()[0], "numpy", numpy.__version__, "torch", torch.__version__)
```

```text
3.13.16 numpy 2.1.3 torch 2.11.0+cu130
```

The YOLO package asks for an older numpy than the one Kaggle has, and without `--no-deps` pip refused to install it. The older numpy inside the archive is no help, because that file is for Python 3.10. With `--no-deps`, pip installs only the YOLO package and leaves Kaggle's numpy and torch alone.

## Checking that it worked

An install that finishes without an error is not proof. The package has to import, load the weights, and run.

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

After a full prediction run, one more cell confirms where the model ran.

```python
import torch
print("GPU available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
print("model ran on:", next(model.model.parameters()).device)
```

Output:

```text
GPU available: True
GPU: Tesla T4
model ran on: cuda:0
```

The package from March 2025 ran with Kaggle's current numpy and torch, on CPU and on GPU, and gave the same three answers on both.

## The risk of `--no-deps`

`--no-deps` switches off pip's check that the versions fit together. The package may then meet a library version it was never tested with, and fail later in a place that is hard to connect to the install.

So the rule I follow is: after an install with `--no-deps`, run one real prediction before trusting anything. Here that was a single slice with a known motor, before the loop over all slices.

## How such an archive is made

I used the host's archive and did not build my own. The usual way is a second notebook with the internet turned on, which downloads the package files without installing them and saves them as its output:

```python
!pip download ultralytics -d ./packages
!tar cfz archive.tar.gz ./packages
```

That notebook is then attached to the offline one, as in the settings above. If I build one myself, it will hold files for the Python that Kaggle runs today, and `--no-deps` should not be needed.

I have not run this cell. It is here so I know where to start when a competition has no ready-made archive.
{: .caution}

## The routine that worked

Old public notebooks break in small ways: a path has moved, a library is newer. One routine got me through every one of these.

1. List what is attached.
2. Run the cell.
3. Read the first error only.
4. Fix that one thing.
5. Run again.

## Words used on this page

| Word | Plain meaning |
| --- | --- |
| Code competition | A competition where I submit a notebook and Kaggle runs it on hidden data. |
| Notebook (kernel) | A program made of cells that runs on Kaggle's machines. Kaggle also calls it a kernel. |
| Input | Data, a model or another notebook's output that is attached to a notebook. |
| Archive | One file that holds many files packed together, such as `archive.tar.gz`. |
| pip | The tool that installs Python packages. |
| Wheel | A `.whl` file: a Python package that is ready to install. |
| Dependency | Another package that a package needs in order to work. |
| Offline | Without an internet connection. |
| Weights | The numbers a model learned in training, saved in a file such as `best.pt`. |

## Check yourself

<details markdown="1">
<summary>Why does <code>pip install ultralytics</code> work while I write the notebook but fail when it is scored?</summary>

It only works if the internet is on in my own run. The scored run always has the internet off. Turning the internet off in the notebook settings makes both runs behave the same way.

</details>

<details markdown="1">
<summary>What do <code>--no-index</code> and <code>--find-links</code> do together?</summary>

`--no-index` stops pip from looking on the internet, and `--find-links` gives it a local folder to look in. Together they make pip install only from files on disk.

</details>

<details markdown="1">
<summary>What does <code>--no-deps</code> leave for me to check?</summary>

Whether the package works with the library versions already installed. Pip no longer checks, so I confirm it by importing the package and running one real prediction.

</details>

> **In one line:** attach the package as a file, install it with `--no-index --find-links`, and after `--no-deps` prove it works with one real prediction.

Back to [the list of methods](/roadmap/kaggle/methods-studied/)
