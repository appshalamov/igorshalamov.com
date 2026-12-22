---
title: "AI in a sales funnel: build the data foundation before the pilot — Igor Shalamov"
url: https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# AI in a sales funnel: build the data foundation before the pilot

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 December 2026, 1 min read.

Teams that bring AI into a sales funnel usually start with a pilot. [Igor Shalamov's review of AI-driven sales funnels](https://igorshalamov.com/research/ai-driven-sales-funnels/), published in Internauka in 2025 and available in English as a [preprint on Zenodo](https://doi.org/10.5281/zenodo.24496814), puts the pilot third. The adoption path it sets out has four steps: assess readiness, build the data foundation, run pilots, then expand.

## Why data comes before the pilot

The review describes an AI funnel as a dynamic path per user, predictive models for purchase, churn and lifetime value, and optimization that runs while the campaign is live. Each of those learns from event data, such as who saw an offer and who bought after it. A pilot started before those events are collected and joined to one user record measures the state of the data more than the model. The review also puts data quality first in its list of obstacles, ahead of integration with existing systems.

## What the data step contains

For an AI systems architect, the practical reading is a checklist for the second step:

- a stable user identifier across channels, so a click in a message and a purchase on the site belong to one person;
- events with timestamps, so models can be trained on the past and tested on the future;
- a control group kept outside the model from day one, so the pilot has something to be compared against, as in [uplift modeling](https://igorshalamov.com/writing/uplift-modeling-explained/).

## What the paper does not claim

The paper is a narrative review. It maps where AI acts at each stage of the funnel and does not measure the effect on conversion; its figures come from secondary sources. The order of the steps is an argument from how the models work, which the pilot then has to confirm on its own data.

## Sources

Igor Shalamov. [AI-driven marketing: the evolution of sales funnels in digital ecosystems](https://igorshalamov.com/research/ai-driven-sales-funnels/). Internauka, No. 25 (389), 2025. English translation: [doi.org/10.5281/zenodo.24496814](https://doi.org/10.5281/zenodo.24496814).

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)
- [Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)
- [Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)
- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
