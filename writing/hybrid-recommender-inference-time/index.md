---
title: "Compute article vectors once: where a hybrid recommender can save time — Igor Shalamov"
url: https://igorshalamov.com/writing/hybrid-recommender-inference-time/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Compute article vectors once: where a hybrid recommender can save time

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 31 December 2026, 1 min read.

In [my 2025 paper on news personalization](https://igorshalamov.com/research/news-personalization-ai/) the most accurate model was also slower than the simplest neural one: 0.12 seconds per recommendation against 0.08. Part of that time can be moved out of the request.

## The numbers

- Hybrid of BERT and LSTM: F1 0.76, 0.12 seconds per recommendation.
- TextCNN: F1 0.60, 0.08 seconds per recommendation.

Both were tested on the public [MIND dataset](https://igorshalamov.com/writing/mind-dataset-news-recommendation/). The paper calls 0.12 seconds acceptable for most systems and names it as a constraint where requests are very frequent.

## What depends on the reader

The hybrid has two encoders. An LSTM reads the sequence of the reader's interactions, so its output changes with each click. BERT reads the text of the article, and its output is the same for each person who opens the feed. The article side can therefore be computed once, at publication, and stored. At request time the system runs the LSTM and the network that combines the two sides. [Two-tower models](https://igorshalamov.com/writing/two-tower-model-explained/) are built around the same separation.

## The price

- **Storage.** One BERT-base vector has 768 numbers, about 3 KB in 32-bit floats. A million articles take about 3 GB. If the combining network attends to every token of the article and not to one vector, the volume grows with the length of the text.
- **Retraining.** A new version of the text encoder produces vectors that cannot be mixed with the old ones, so the whole archive has to be computed again before the switch.
- **New articles.** An article cannot be recommended by this model until its vector is ready, which makes encoding a step of the publishing pipeline.

## What the paper leaves open

The paper reports total inference time and does not split it by component. Precomputing the article vectors is an engineering conclusion from the architecture, and the gain has to be measured on the system where it is applied.

## Source

Igor Shalamov. [Personalization of news content using AI: architecture and efficiency of neural network systems](https://igorshalamov.com/research/news-personalization-ai/). European Journal of Technical and Natural Sciences, No. 4–5, 2025, pp. 18–29.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)
- [Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)
- [Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)
- [In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)
- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/hybrid-recommender-inference-time/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
