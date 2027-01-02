---
title: "Tune a nearest-neighbour baseline before trusting a neural recommender — Igor Shalamov"
url: https://igorshalamov.com/writing/simple-baselines-neural-recommenders/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Tune a nearest-neighbour baseline before trusting a neural recommender

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 1 January 2027, 2 min read.

In 2019 three researchers took 18 neural recommendation algorithms published at top conferences and tried to run them again. The result is a good reason to begin a recommender project with the simplest method that could work.

## What the paper found

Maurizio Ferrari Dacrema, Paolo Cremonesi and Dietmar Jannach looked at top-n recommendation: the task of giving each user a short ranked list.

- 7 of the 18 algorithms could be reproduced with reasonable effort.
- 6 of those 7 could often be outperformed by comparably simple heuristics, such as nearest-neighbour or graph-based methods.
- The remaining one clearly beat the baselines, but did not consistently beat a well-tuned linear ranking method that uses no neural network.

The authors name the choice of baselines as one of the problems in how such research is done. The code of their experiments is public.

## What a nearest-neighbour baseline is

Item-based nearest neighbours count how often two items are chosen by the same people, normalise by popularity, and recommend the items closest to what the user already has. It has a few settings: the number of neighbours, the similarity measure, and a shrinkage term that holds back pairs seen only a few times. Those settings need a search on validation data, the same as the learning rate of a network does.

## How I would use this in a design

This part is my reasoning, not a result from the paper.

- **Equal tuning.** The baseline gets the same data split, the same metric and a comparable number of tuning runs as the new model.
- **A price for the difference.** A network brings training hardware, a serving path and retraining. The gain over the tuned baseline is what pays for them, and the gain over an untuned one says little.
- **A fallback.** The baseline stays in the system after launch. If the main model fails or its features arrive late, the feed still has a sensible order.

## Where it does not settle the question

The study covers the algorithms it covers, on the datasets of the original papers. Simple neighbour methods need interactions, so they have nothing to say about an item published a minute ago. That is the [cold start](https://igorshalamov.com/writing/cold-start-new-items-new-users/) case, where a model that reads the content has an input the baseline lacks. And an offline win of either side still has to be confirmed on users: offline and online results [can disagree](https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/).

## Source

M. Ferrari Dacrema, P. Cremonesi, D. Jannach. [Are We Really Making Much Progress? A Worrying Analysis of Recent Neural Recommendation Approaches](https://doi.org/10.1145/3298689.3347058). RecSys 2019. Open copy: [arXiv:1907.06902](https://arxiv.org/abs/1907.06902).

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)
- [Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)
- [Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)
- [In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)
- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/simple-baselines-neural-recommenders/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
