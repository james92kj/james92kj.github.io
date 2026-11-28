---
layout: page
title: exploration in bandits
description: how much random exploration does an epsilon-greedy agent need?
img: assets/img/posts/2026-11-28-bandit-epsilon-greedy/optimal.png
importance: 1
category: machine learning
related_publications: false
---

> Sample project. Replace it with your own, or delete `_projects/1_bandit_exploration.md`.

I compared ε-greedy agents with ε ∈ {0, 0.01, 0.1} on the classic 10-armed bandit testbed, averaged over 500 runs of 1,000 steps.

**Result:** ε = 0.1 picks the best arm **82%** of the time by the end, versus **35%** for a purely greedy agent.

{% include figure.liquid loading="eager" path="assets/img/posts/2026-11-28-bandit-epsilon-greedy/optimal.png" class="img-fluid rounded z-depth-1" %}

Full write-up with the setup, maths and code: [experiment log](/blog/2026/bandit-epsilon-greedy/).
