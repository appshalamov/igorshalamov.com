---
title: "One pipeline for intent, sentiment and toxicity — Igor Shalamov"
url: https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# One pipeline for intent, sentiment and toxicity

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 November 2026, 1 min read.

A pattern from AI communication automation: do not build three separate classifiers when one shared encoder will do.

Intent, sentiment and toxicity all read the same message. A shared text encoder with three small heads:

- runs one forward pass instead of three;
- keeps the three labels consistent with each other;
- lets new heads (language, urgency) be added cheaply.

The heads still get separate thresholds and separate evaluation, because the cost of a mistake differs: a missed toxic message is not the same as a misread intent.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Delayed conversions: a user who has not converted yet is not a negative](https://igorshalamov.com/writing/delayed-conversions-not-negatives/)
- [Out-of-scope intent detection: the number missing next to accuracy](https://igorshalamov.com/writing/out-of-scope-intent-detection/)
- [Log features at serving time, and train on the log](https://igorshalamov.com/writing/log-features-at-serving-time/)
- [Wide & Deep: the model that lost offline and won the A/B test](https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/)
- [CUPED: use pre-experiment data to shorten an A/B test](https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
