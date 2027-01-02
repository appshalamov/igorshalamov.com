---
title: "Test a recommender on noisy clicks, not only on a clean test set — Igor Shalamov"
url: https://igorshalamov.com/writing/recommender-noise-robustness-test/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Test a recommender on noisy clicks, not only on a clean test set

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 24 December 2026, 1 min read.

Click histories contain clicks that say nothing about interest: a mis-tap, a phone handed to a child, a headline opened by accident. A recommender that scores well on a clean test set can still lose quality once that noise is in the input, so the noise belongs in the evaluation.

## What the experiment showed

In [my 2025 paper on news personalization](https://igorshalamov.com/research/news-personalization-ai/) I compared several models on the [MIND dataset](https://igorshalamov.com/writing/mind-dataset-news-recommendation/), then added 10 percent random interactions and measured precision again.

- The hybrid of BERT and LSTM lost 5 percent of its precision.
- TextCNN lost 12 percent.
- Matrix factorization lost 15 percent.

## Why the gap is plausible

One reading is that the hybrid has a second source of evidence. Matrix factorization knows a reader only through the clicks, so a random click moves the whole profile. The hybrid also reads the text of the articles, which a stray click does not change. This is an interpretation of the result: the paper measured the drop, not its cause.

## How to run the test

1. **Corrupt a fixed share of the history.** Replace or insert 5, 10 and 20 percent random interactions in the input, with a fixed random seed so every model sees the same damage.
2. **Keep the test labels clean.** The question is how well the model finds the real interest through the noise.
3. **Report the relative drop next to the headline metric**, for example `drop = 1 − precision_noisy / precision_clean`, for every candidate model.
4. **Add the noise your product has.** Uniformly random clicks are the simplest kind. Bots and shared accounts leave patterns, and those patterns should be replayed as separate tests.

## Limits

The experiment is offline and uses one noise level. How much a drop in offline precision costs with live readers is a question for an A/B test, as the note on [evaluating recommendation systems](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/) explains.

## Source

Igor Shalamov. [Personalization of news content using AI: architecture and efficiency of neural network systems](https://igorshalamov.com/research/news-personalization-ai/). European Journal of Technical and Natural Sciences, No. 4–5, 2025, pp. 18–29.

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

Canonical page: https://igorshalamov.com/writing/recommender-noise-robustness-test/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
