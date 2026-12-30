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

- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)
- [Fine-tuning epochs can decide which model wins the comparison](https://igorshalamov.com/writing/fine-tuning-epochs-model-comparison/)
- [Position bias: give the slot its own tower and drop it at serving](https://igorshalamov.com/writing/position-bias-shallow-tower/)
- [Delayed conversions: a user who has not converted yet is not a negative](https://igorshalamov.com/writing/delayed-conversions-not-negatives/)
- [Out-of-scope intent detection: the number missing next to accuracy](https://igorshalamov.com/writing/out-of-scope-intent-detection/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
