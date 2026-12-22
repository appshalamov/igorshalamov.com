---
title: "A recommender learns from what it showed: design the feedback loop — Igor Shalamov"
url: https://igorshalamov.com/writing/recommender-feedback-loop-exploration/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# A recommender learns from what it showed: design the feedback loop

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 18 December 2026, 2 min read.

A recommender is trained on clicks, and users can only click what the recommender already showed them. The next model learns from data the previous model chose. Allison Chaney, Brandon Stewart and Barbara Engelhardt call this algorithmic confounding. In their RecSys 2018 paper, simulations show that training on such data homogenizes user behaviour without increasing utility.

## Why it is an architecture problem

No single model causes the loop. It comes from how serving, logging and training are wired together, so it has to be handled in the design of the system. The same loop runs in a [referral system](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/): the model picks whom to invite, and next month it learns only from the invitations it chose to send. In an [AI growth system](https://igorshalamov.com/writing/what-is-an-ai-growth-system/) the feedback loop is one of the layers, next to data, models and actions.

## Three parts that break the loop

1. **Exploration slots.** A small, fixed share of positions goes to items the model is unsure about, chosen at random or by a bandit policy. The data keeps covering the catalogue, and new items get a chance to collect signal.
2. **Logged propensities.** The serving log stores what was shown, where, and with what probability. Training can then reweight examples by the inverse of that probability, instead of treating exposure as a choice the user made.
3. **A random holdout.** A small group sees no personalisation. It is the fair baseline for the question of whether the model still helps, and it gives clean data for the next model, the same reason [uplift modeling](https://igorshalamov.com/writing/uplift-modeling-explained/) trains only on randomised tests.

## How to see the loop narrowing

Offline accuracy does not show it, because the test set comes from the same loop. Track the share of the catalogue that gets shown, the concentration of impressions on the top items, and how often users see items outside their usual categories, and compare each with the holdout group. If personalised users drift toward fewer items while the holdout does not, the loop is narrowing their choice. More on choosing these measures is in [how to measure personalization](https://igorshalamov.com/writing/how-to-measure-personalization/).

## Source

Allison J. B. Chaney, Brandon M. Stewart, Barbara E. Engelhardt. [How algorithmic confounding in recommendation systems increases homogeneity and decreases utility](https://doi.org/10.1145/3240323.3240370). Proceedings of the 12th ACM Conference on Recommender Systems (RecSys 2018), pp. 224–232.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)
- [Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)
- [Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/recommender-feedback-loop-exploration/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
