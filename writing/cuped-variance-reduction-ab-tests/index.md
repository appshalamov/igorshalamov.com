---
title: "CUPED: use pre-experiment data to shorten an A/B test — Igor Shalamov"
url: https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# CUPED: use pre-experiment data to shorten an A/B test

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 24 December 2026, 2 min read.

Much of the noise in an A/B test comes from differences between users that existed before the test began. Heavy users stay heavy and light users stay light, whichever variant they land in. Alex Deng, Ya Xu, Ron Kohavi and Toby Walker showed at WSDM 2013 how to subtract that part, and called the method CUPED.

## The adjustment

For each user, take the metric during the experiment, `Y`, and the same metric before it, `X`. The adjusted metric is `Y_cv = Y − θ (X − mean(X))`, with `θ = cov(Y, X) / var(X)`. Randomization makes the average of `X` equal in both groups in expectation, so the estimated effect stays unbiased.

The variance becomes `var(Y) (1 − ρ²)`, where `ρ` is the correlation between the two periods. A correlation of 0.7 removes about half of the variance. On Bing the authors report a reduction of about 50 percent, which gives the same statistical power with half of the users or half of the duration.

## Practical rules from the paper

- The same metric from the pre-period is usually the best covariate.
- A pre-period of one to two weeks works well: a shorter one matches too few users, a longer one is less correlated with the experiment.
- The covariate must not be affected by the treatment. Data from before the launch satisfies this by construction.

## Where it stops in a growth system

An AI systems architect who tests growth systems meets the limit quickly. A [referral program](https://igorshalamov.com/writing/how-to-build-a-referral-program/) or an onboarding flow is tested on people who have just arrived, and they have no pre-period. The paper names new users as the case without data to work with. For existing users, such as the ones deciding whether to send an invitation, the history is there and the method applies.

In a mixed population, the authors suggest a second covariate that marks whether the user appeared in the pre-period. Users with history then get the reduction, and the others stay in the test.

## Source

A. Deng, Y. Xu, R. Kohavi, T. Walker. [Improving the sensitivity of online controlled experiments by utilizing pre-experiment data](https://doi.org/10.1145/2433396.2433413). Proceedings of WSDM 2013, pp. 123–132.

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

Canonical page: https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
