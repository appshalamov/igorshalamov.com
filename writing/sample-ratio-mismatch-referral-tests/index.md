---
title: "Check the group sizes before reading an A/B test — Igor Shalamov"
url: https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Check the group sizes before reading an A/B test

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 30 December 2026, 2 min read.

MSN tested a carousel with 16 cards against the usual 12, and the analysis showed engagement going down. The result was wrong, and the sizes of the two groups gave it away.

## What happened at MSN

The group with 16 cards had fewer users in the analysis than the configured split should have produced. Some people in it clicked so much that they crossed the threshold of the bot filter and were removed from the data. The most engaged users of the new version were missing from its own result. After the bot classification was accounted for, the conclusion flipped and the feature shipped.

Aleksander Fabijan and co-authors describe the case in a KDD 2019 paper on sample ratio mismatch: the observed split differs from the planned one by more than chance allows. About 6 percent of experiments at Microsoft over a year had it.

## The test

The eye does not catch the problem. The paper gives 821,588 users against 815,482. It looks like an even split, and the probability of getting it by chance is below 1 in 500,000. For a planned 50/50 split the chi-square statistic is

`(a - b)^2 / (a + b) = 22.8`

with one degree of freedom, a p-value of about 0.000002. The check needs two counts and runs before any metric is opened. If it fails, the metrics wait until the cause is found.

## Where a referral test can break

Take a test of a larger bonus for inviting friends. This part is my reasoning about the design, not a result from the paper.

- **The fraud filter.** Rules remove accounts that invite too many people too fast. A larger bonus produces more such accounts, honest ones included. If the rules run before the analysis, they cut the two groups unequally.
- **The point of counting.** If users enter the analysis when they open the invite screen, and one version makes that screen easier to reach, the groups differ from the first step. Count from the moment of assignment.
- **Lost events.** A new version that redirects or loads more slowly can lose the first event of some users.

The filter can stay. I would report the result with it and without it, and compare the share of removed accounts in each group. A difference in that share is a finding about the bonus. The same discipline applies to [variance reduction](https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/) and to [uplift models](https://igorshalamov.com/writing/uplift-modeling-explained/): both assume that the groups were comparable at the start.

## Source

A. Fabijan, J. Gupchup, S. Gupta, J. Omhover, W. Qin, L. Vermeer, P. Dmitriev. [Diagnosing Sample Ratio Mismatch in Online Controlled Experiments: A Taxonomy and Rules of Thumb for Practitioners](https://doi.org/10.1145/3292500.3330722). KDD 2019.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)
- [Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)
- [Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)
- [In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)
- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
