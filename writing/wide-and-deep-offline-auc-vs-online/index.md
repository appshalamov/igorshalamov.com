---
title: "Wide & Deep: the model that lost offline and won the A/B test — Igor Shalamov"
url: https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Wide & Deep: the model that lost offline and won the A/B test

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 25 December 2026, 2 min read.

In the Wide & Deep paper from Google, the deep model lost to the baseline offline and beat it with live users. Heng-Tze Cheng and co-authors ranked apps on Google Play in 2016 and reported both numbers in one table, which makes it a useful reference for anyone choosing a recommender by its offline score.

## The two halves of the model

The wide half is a linear model over hand-made feature crosses. It memorizes: which combinations of installed app and shown app led to an install. The deep half is a neural network over embeddings. It generalizes to combinations that were rare or absent in the logs. The paper trains both halves together and adds their outputs into one prediction.

## The numbers

- **Wide only (control):** offline AUC 0.726.
- **Deep only:** offline AUC 0.722, online app acquisitions +2.9 percent against the control.
- **Wide & Deep:** offline AUC 0.728, online app acquisitions +3.9 percent against the control.

The A/B test ran for three weeks with 1 percent of users in each group. Ranked by AUC, the deep model comes last. Ranked by what users did, the control comes last.

## Why offline and online disagree

The authors give one possible reason. Offline, the impressions and labels are fixed, so a model is graded on what an older system chose to show. Online, it can put new items in front of people and learn from the response. This is the same mechanism as the [recommender feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/): the log describes the old system as much as it describes the users.

## What it changes in practice

I design [AI growth systems](https://igorshalamov.com/writing/what-is-an-ai-growth-system/) as an AI systems architect, and the ranked item there may be an app, an article or an invitation. The same rule applies: an offline score decides which models earn a live test, and the live test picks the winner. A small offline loss is a weak reason to drop a model that ranks in a different way from the current one. A large loss is still a good reason, because live traffic is limited. The note on [evaluating recommendation systems](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/) covers which offline metrics to use at each stage.

## Limits

This is one product and one experiment, with a baseline the authors describe as highly optimized. It shows that the two rankings can disagree; it does not say how often they do.

## Source

H.-T. Cheng et al. [Wide & Deep Learning for Recommender Systems](https://doi.org/10.1145/2988450.2988454). Proceedings of the 1st Workshop on Deep Learning for Recommender Systems, 2016, pp. 7–10. Open version: [arXiv:1606.07792](https://arxiv.org/abs/1606.07792).

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)
- [Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)
- [Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)
- [Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)
- [In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
