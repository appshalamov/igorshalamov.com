---
title: "Real-time news classification: speed against accuracy — Igor Shalamov"
url: https://igorshalamov.com/writing/real-time-news-classification-speed-vs-accuracy/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Real-time news classification: speed against accuracy

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 November 2026, 1 min read.

Real-time news classification has one central trade-off, easy to state and hard to tune.

A larger model classifies better but answers later. A news stream punishes lateness: a perfectly labelled story that arrives ten minutes late is worth less than a good label now.

## Common answers

- A fast first-pass classifier, with a heavier model for uncertain cases only.
- Distilled models that keep most of the accuracy at a fraction of the cost.
- Confidence thresholds that decide when to wait for the second opinion.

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

Canonical page: https://igorshalamov.com/writing/real-time-news-classification-speed-vs-accuracy/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
