---
title: "Delayed conversions: a user who has not converted yet is not a negative — Igor Shalamov"
url: https://igorshalamov.com/writing/delayed-conversions-not-negatives/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Delayed conversions: a user who has not converted yet is not a negative

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 26 December 2026, 2 min read.

A user who has not converted yet is not a negative example. Olivier Chapelle showed what that confusion costs in a KDD 2014 paper on display advertising at Criteo, where a conversion can follow a click by up to 30 days.

## How late conversions arrive

- 35 percent of conversions came within one hour of the click;
- about 50 percent came after 24 hours;
- 13 percent came after two weeks.

These figures belong to one ad network. The paper cites another exchange where 95.5 percent of conversions came within an hour, so the delay has to be measured in each system.

## Two simple answers, two costs

**Label every unconverted click as zero.** Recent clicks are then marked negative before their conversions arrive. In the paper this naive model underpredicted the conversion rate by 21 percent on average.

**Wait for the full window.** The labels are complete, and the model is a month old. After 26 days, 11.3 percent of the traffic came from campaigns that did not exist on the first day.

## Modelling the delay

Chapelle trains two models together. One predicts whether the user will convert, the other predicts how long the conversion takes if it happens. A click from an hour ago with no conversion counts as weak evidence. A click from three weeks ago with no conversion counts as strong evidence. The idea comes from survival analysis, where some outcomes are not yet observed when the study is read.

## The same shape in a referral system

An invited friend may register days after the invitation, so a model that [ranks whom to invite](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/) meets the same problem. I would settle it in the data layer before choosing a model:

1. Store the time of the decision and the time of the outcome, next to the [features logged at serving time](https://igorshalamov.com/writing/log-features-at-serving-time/).
2. Keep "not yet" as a label separate from "no". A row becomes a "no" only when its window has closed.
3. Plot the delay curve first. It shows how long a fair window has to be and whether a delay model is worth its complexity.

If nearly all outcomes arrive within a day, a short window is enough. If half arrive later, as at Criteo, the delay belongs in the model. The same check applies to any [AI-driven sales funnel](https://igorshalamov.com/research/ai-driven-sales-funnels/) that predicts purchases.

## Source

O. Chapelle. [Modeling Delayed Feedback in Display Advertising](https://doi.org/10.1145/2623330.2623634). KDD 2014, pp. 1097–1105.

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

Canonical page: https://igorshalamov.com/writing/delayed-conversions-not-negatives/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
