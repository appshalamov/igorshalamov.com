---
title: "Log features at serving time, and train on the log — Igor Shalamov"
url: https://igorshalamov.com/writing/log-features-at-serving-time/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Log features at serving time, and train on the log

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 25 December 2026, 2 min read.

A referral model can learn from the future without anyone noticing. Suppose one of its features is the number of invitations a user has sent. The model decided on Monday, and the training set is built on Friday by joining Monday's decisions to the current user table. The count now includes invitations sent because of that decision. Offline the feature looks excellent. In production it is never available in that form.

## Training-serving skew

Martin Zinkevich's [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml), Google's guide for engineers, calls the wider problem training-serving skew: a difference between performance during training and performance during serving. It lists three causes: the two pipelines handle data differently, the data changes between training and serving, or the model feeds back into its own input.

Rule 31 describes the case above: a table joined at training and at serving time may change in between, so the same item gets two different predictions. Rule 29 gives the fix. Save the features used at serving time to a log, and train on that log. The guide says the YouTube home page made this switch with significant quality improvements and a reduction in code complexity.

## What one record contains

In an AI growth system I would put this log in the first version of the design. Each decision gets one record:

- a decision ID, the user and the time;
- the candidates that were scored and the one that was shown;
- the feature values exactly as the model received them;
- the model version and its scores.

The outcome, such as an invitation or a purchase, arrives later and joins by decision ID. The same record serves evaluation: an [uplift model](https://igorshalamov.com/writing/uplift-modeling-explained/) also needs to know who was in the control group at the moment of the decision.

## What it costs

- **Storage.** Where logging everything is too expensive, the guide suggests a small fraction of examples, enough to check that training and serving agree.
- **Waiting.** A new feature has no history until it has been logged for a while. For a table that changes slowly, an hourly or daily snapshot gets reasonably close, although the guide notes that it does not fully resolve the problem.
- **Privacy.** The log holds user data, so it needs a retention period and a way to delete one person's records.

## Source

Martin Zinkevich. [Rules of Machine Learning: Best Practices for ML Engineering](https://developers.google.com/machine-learning/guides/rules-of-ml). Google for Developers, rules 29, 31, 32 and 37.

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

Canonical page: https://igorshalamov.com/writing/log-features-at-serving-time/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
