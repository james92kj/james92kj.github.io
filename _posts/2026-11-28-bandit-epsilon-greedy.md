---
layout: post
title: "Experiment: how much exploration does a 10-armed bandit need?"
date: 2026-11-28 20:00:00+0530
description: epsilon-greedy agents on the classic 10-armed testbed, with plots and code
tags: reinforcement-learning bandits exploration
categories: experiments
related_posts: false
---

> This is a sample experiment log to show the post format. Replace it with your own experiments, or delete it.

## TL;DR

On the classic 10-armed testbed, ε-greedy with **ε = 0.1** picks the best arm about **82%** of the time after 1,000 steps, versus **35%** for pure greedy. A little exploration goes a long way.

## Hypothesis

A purely greedy agent locks onto whichever arm looks good early and never finds the true best arm. Some random exploration should raise long-run reward, at a small short-term cost.

## Setup

| Item         | Value                                   |
| ------------ | --------------------------------------- |
| Environment  | 10 arms, $$q_*(a) \sim \mathcal{N}(0, 1)$$, reward $$\sim \mathcal{N}(q_*(a), 1)$$ |
| Agents       | ε-greedy with ε ∈ {0, 0.01, 0.1}        |
| Steps / runs | 1,000 steps, averaged over 500 runs     |
| Seed         | 0                                       |

Action values are updated with the incremental sample average:

$$
Q_{n+1}(a) = Q_n(a) + \frac{1}{N(a)}\bigl(R_n - Q_n(a)\bigr)
$$

and the policy is

$$
A_t =
\begin{cases}
\arg\max_a Q_t(a) & \text{with probability } 1-\varepsilon \\
\text{a random arm} & \text{with probability } \varepsilon
\end{cases}
$$

## Results

Averages over the last 100 steps:

| ε    | Avg. reward | % optimal action |
| ---- | ----------: | ---------------: |
| 0    | 1.03        | 34.6%            |
| 0.01 | 1.27        | 58.8%            |
| 0.1  | **1.41**    | **82.2%**        |

{% include figure.liquid loading="eager" path="assets/img/posts/2026-11-28-bandit-epsilon-greedy/reward.png" class="img-fluid rounded z-depth-1" %}
<div class="caption">Average reward per step for each ε.</div>

{% include figure.liquid loading="eager" path="assets/img/posts/2026-11-28-bandit-epsilon-greedy/optimal.png" class="img-fluid rounded z-depth-1" %}
<div class="caption">How often each agent picks the truly best arm.</div>

## Code

```python
import numpy as np

def run(eps, K=10, T=1000, runs=500, rng=np.random.default_rng(0)):
    rewards = np.zeros(T)
    for _ in range(runs):
        q = rng.normal(0, 1, K)            # true arm values
        Q, N = np.zeros(K), np.zeros(K)    # estimates and counts
        for t in range(T):
            a = rng.integers(K) if rng.random() < eps else int(np.argmax(Q))
            r = rng.normal(q[a], 1)
            N[a] += 1
            Q[a] += (r - Q[a]) / N[a]
            rewards[t] += r
    return rewards / runs
```

## What I learned

- Greedy is fastest at first, then plateaus because it never revisits arms it underestimated.
- ε = 0.1 learns fastest here; ε = 0.01 is slower but would likely overtake it given many more steps.

## Next steps

- Try optimistic initial values and UCB on the same testbed.
- Run 10,000 steps to see whether ε = 0.01 catches up.
