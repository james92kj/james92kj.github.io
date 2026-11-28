---
# Copy this file to _posts/YYYY-MM-DD-short-title.md and fill it in.
layout: post
title: "Experiment: <what you tested>"
date: 2026-01-01 10:00:00+0530
description: one line shown in the blog list
tags: model dataset technique
categories: experiments
related_posts: false
---

## TL;DR

One or two sentences: what you tried and the headline result.

## Hypothesis

What you expected to happen and why.

## Setup

| Item         | Value                 |
| ------------ | --------------------- |
| Model        |                       |
| Dataset      |                       |
| Hardware     | e.g. 1x RTX 4090      |
| Seeds / runs |                       |
| Code         | [repo/commit](https://github.com/james92kj/) |

Key equation, if any (math uses double dollar signs, inline too: $$\eta = 3 \times 10^{-4}$$):

$$
\mathcal{L}(\theta) = \mathbb{E}_{(x,y)\sim\mathcal{D}}\left[\ell(f_\theta(x), y)\right]
$$

## Results

| Variant  | Metric 1 | Metric 2 |
| -------- | -------: | -------: |
| Baseline |          |          |
| Ours     |          |          |

{% include figure.liquid loading="eager" path="assets/img/posts/YYYY-MM-DD-short-title/plot.png" class="img-fluid rounded z-depth-1" %}
<div class="caption">What the plot shows.</div>

## Code

```python
# the snippet that matters
```

## What I learned

-

## Next steps

-
