---
title: "Fine-tuning epochs can decide which model wins the comparison — Igor Shalamov"
url: https://igorshalamov.com/writing/fine-tuning-epochs-model-comparison/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Fine-tuning epochs can decide which model wins the comparison

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 28 December 2026, 1 min read.

Three epochs of fine-tuning or ten: in a news recommender that choice decided whether the more complex model looked worth building. The result comes from [my 2025 paper on news personalization](https://igorshalamov.com/research/news-personalization-ai/), tested on the public [MIND dataset](https://igorshalamov.com/writing/mind-dataset-news-recommendation/).

## The numbers

The hybrid model reads each article with BERT and the reader's history with an LSTM. The F1 scores were:

- hybrid, BERT fine-tuned for 3 epochs: 0.68;
- hybrid, BERT fine-tuned for 10 epochs: 0.76;
- BERT-base alone, as reported in the results table: 0.70.

Stopped at 3 epochs, the hybrid would have ranked below the simpler model, and a team could have dropped the architecture. The design was the same in both runs. What changed was how far the text encoder had adapted to the language of news.

## What to do with this in a comparison

1. **Tune every candidate.** Each model gets its own search over epochs. A baseline tuned less than the new model makes the new model look better than it is, and the reverse holds too.
2. **Report the budget next to the metric.** A table with F1 and no training settings cannot be checked.
3. **Look at the edge of the search.** If the best value is the largest one tried, the search has not found the optimum yet.

## What the paper leaves open

The search covered 3, 5 and 10 epochs, so 10 is the edge, and the paper does not show where the gain stops. It also does not state which number of epochs stands behind the BERT-base row, so the comparison with 0.70 is a reading of the table and not a separate experiment. All of these are offline scores; how they relate to live behaviour is a question for an [online test](https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/).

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

Canonical page: https://igorshalamov.com/writing/fine-tuning-epochs-model-comparison/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
