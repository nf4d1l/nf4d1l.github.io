---
title: Selective scientific solver routing
area: ML
description: When a solver can abstain, how often does it deliver a verified answer within budget?
status: Accepted paper · MultiRobust workshop at AAAI 2027
order: -2
tags: [machine-learning, scientific-computing, distribution-shift]
links:
  - label: "OpenReview · MultiRobust #141"
    url: https://openreview.net/forum?id=LJMJRcPc7J
---

I independently reimplemented VerifyRoute and compared six routing policies across nine solvers for linear systems, root finding and numerical integration. The router can skip a task when no solver meets its reliability and cost constraints.

## What changes when we count skipped tasks?

| Evaluation | Tasks attempted | Verified within budget among attempts | Verified within budget among all tasks |
|---|---:|---:|---:|
| In distribution | 41.3% | 95.2% | 39.3% |
| Out of distribution | 41.3% | 75.8% | 31.3% |

In distribution, the router attempted about 41 out of every 100 tasks and returned about 39 verified answers within budget. Under shift it attempted a similar fraction and returned about 31.

VerifyRoute had the highest conditional reliability in both splits, while simpler policies achieved higher overall yield. It was the only policy to move from dominated to nondominated under shift on the measured objectives. The overhead analysis did not establish when deployment would pay off.
