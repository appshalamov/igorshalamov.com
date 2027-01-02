---
title: "In-batch negatives punish popular items, and one subtraction corrects it — Igor Shalamov"
url: https://igorshalamov.com/writing/two-tower-sampling-bias-correction/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# In-batch negatives punish popular items, and one subtraction corrects it

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 30 December 2026, 2 min read.

A two-tower recommender trained on clicks learns to hold popular items down. The cause is the way its negative examples are chosen, and the correction is one subtraction during training.

## Where the bias comes from

A [two-tower model](https://igorshalamov.com/writing/two-tower-model-explained/) learns from pairs of a user and a clicked item. It also needs items the user did not click. Scoring the whole catalogue at every step is too expensive, so the usual source is the same batch: the clicks of other users serve as negatives. Clicks follow a power law. A popular item lands in many batches and is used as a negative far more often than a rare one, so its score falls for a reason that has nothing to do with the user's taste.

## The correction

Xinyang Yi and co-authors at Google (RecSys 2019) replace the score in the training loss:

`s_c(x, y) = s(x, y) - log(p_y)`

Here `s(x, y)` is the inner product of the user and item vectors, and `p_y` is the probability that item y appears in a random batch. The correction belongs to the loss. At serving time retrieval still uses the plain inner product, so the nearest neighbour index does not change.

## What it gave

On a YouTube corpus of 10 million videos, at the best temperature setting (0.05) for both models:

- Recall@50 was 0.4586 without the correction and 0.5322 with it;
- Recall@5 was 0.2069 without it and 0.2150 with it;
- in a live A/B test the uncorrected model improved the engagement metric by 0.20 percent over production, the corrected one by 0.37 percent.

The gain is small at the top of the list and larger further down. For a retrieval stage that hands candidates to a ranker, the deeper cut-offs matter more.

## Estimating the probability in a stream

A fixed table of counts goes stale when new items arrive all the time. The authors track the average number of training steps between two appearances of the same item. An item seen once every 50 steps has a probability of about 1/50 per batch. The estimate lives in hashed arrays, so it needs no fixed vocabulary, and a learning rate decides how quickly old behaviour is forgotten.

## What I would watch

The estimator is a component of the retrieval system and deserves its own monitoring. If it drifts, training continues, the loss looks normal and the error reaches the model with no failure in any log. Two checks are cheap: compare the estimated frequencies with exact counts over a recent window, and read recall separately for popular and rare items. The second one also shows whether the correction has gone too far. It does not remove the [feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/): the clicks still come from what the previous model chose to show.

## Source

X. Yi, J. Yang, L. Hong, D. Z. Cheng, L. Heldt, A. Kumthekar, Z. Zhao, L. Wei, E. Chi. [Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations](https://doi.org/10.1145/3298689.3346996). RecSys 2019.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)
- [Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)
- [Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)
- [Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)
- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/two-tower-sampling-bias-correction/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
