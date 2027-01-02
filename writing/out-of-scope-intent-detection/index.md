---
title: "Out-of-scope intent detection: the number missing next to accuracy — Igor Shalamov"
url: https://igorshalamov.com/writing/out-of-scope-intent-detection/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Out-of-scope intent detection: the number missing next to accuracy

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 26 December 2026, 2 min read.

An intent classifier can be right on 96.9 percent of the questions it was built for and still miss most of the questions it was not built for. Stefan Larson and co-authors measured both in 2019. Their dataset has 150 intents in 10 domains, with 22,500 queries that match an intent and 1,200 that match none.

## What the paper measured

Three of the BERT results from Table 2 show the gap. Accuracy covers the 150 supported intents; recall is the share of out-of-scope queries that the system recognised as such.

- **An extra "out of scope" class**, trained on 100 examples: accuracy 96.9, recall 40.3.
- **A threshold on the model's probability**: accuracy 96.2, recall 52.3.
- **The extra class with 150 more out-of-scope examples**: accuracy 96.7, recall 59.2.

Accuracy barely moves between the three rows. A team that reports only accuracy would not see that they behave differently on unsupported questions.

## Why it matters for automated replies

I work on [feedback automation](https://igorshalamov.com/writing/feedback-system-in-a-messenger/) as AI Software Architect at Appvillis UAB, the developer of the Nicegram messenger. Users write whatever is on their mind, and the list of intents is finite. A message outside the list should reach a person instead of being pushed into the nearest category. The authors choose recall for the same reason: a missed out-of-scope query gives the user a completely wrong response, while a false alarm only produces a fallback.

This is a different failure from low confidence. A [reject option](https://igorshalamov.com/writing/automated-replies-reject-option/) handles messages where the model hesitates between known intents. An out-of-scope message can receive a high score for the wrong intent, so a threshold alone catches only part of them.

## What I would build in

1. **A separate line in the evaluation report.** Out-of-scope recall next to accuracy, on a test set that contains real unsupported questions.
2. **Collection from the first week.** Messages people had to answer by hand are the source of out-of-scope examples. The paper notes that such data is hard to collect on purpose: only about 69 percent of the queries written for it turned out to be out of scope.
3. **A review of the list of intents.** When many out-of-scope messages share a topic, that topic is a candidate for a new intent.

## Source

S. Larson, A. Mahendran, J. J. Peper et al. [An Evaluation Dataset for Intent Classification and Out-of-Scope Prediction](https://arxiv.org/abs/1909.02027). EMNLP-IJCNLP 2019.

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

Canonical page: https://igorshalamov.com/writing/out-of-scope-intent-detection/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
