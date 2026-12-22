---
title: "Qini curve vs uplift curve: checking an uplift model against random targeting — Igor Shalamov"
url: https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Qini curve vs uplift curve: checking an uplift model against random targeting

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 19 December 2026, 2 min read.

An [uplift model](https://igorshalamov.com/writing/uplift-modeling-explained/) ranks users by how much a treatment, such as a referral bonus, changes their behaviour. It cannot be checked like a classifier, because no user is seen both with and without the bonus. The standard check is the Qini curve: does the ranking beat random targeting? Nicholas Radcliffe proposed it as the uplift counterpart of the Gini coefficient and the Lorenz curve used for response models; his 2007 paper in the Direct Marketing Analytics Journal is the usual reference.

## How the Qini curve is built

1. Take a randomised test: a treated group that got the bonus and a control group that did not.
2. Score both groups with the model and sort all users by predicted uplift, highest first.
3. At each depth of the list, count conversions among treated users and among control users, and scale the control count to the size of the treated group: `Q(k) = Y_T(k) - Y_C(k) * N_T(k) / N_C(k)`.
4. Draw the straight line from zero to the total gain at full depth. That line is random targeting.

The area between the curve and the line is the Qini coefficient. A model with no signal stays on the line; a good one rises fast and early.

## How the uplift curve differs

The uplift curve, often reported next to it, takes the difference in conversion rates at each depth and multiplies it by the number of users reached: `U(k) = (Y_T(k) / N_T(k) - Y_C(k) / N_C(k)) * (N_T(k) + N_C(k))`. The two agree when treatment and control are split in the same proportion at every depth of the ranking. When the split drifts, for example because the model ranks treated users higher, the curves disagree. Papers on uplift evaluation note that several definitions of both curves are in use, so a report has to say which one it used.

## Reading the curve as a budget

For a referral bonus, the depth where the Qini curve stops rising is the most users the bonus is ever worth: past it, extra bonuses go to users who would invite anyway or who react badly. Once the cost of the bonus is subtracted from each extra invitation, the best depth comes earlier. The video below walks through the four kinds of users behind this shape.

## Sources

Nicholas Radcliffe. [Using control groups to target on predicted lift: Building and assessing uplift models](https://www.research.ed.ac.uk/en/publications/using-control-groups-to-target-on-predicted-lift-building-and-ass). Direct Marketing Analytics Journal, 2007, pp. 14–21.

Nicholas Radcliffe, Patrick Surry. [Quality measures for uplift models](https://www.stochasticsolutions.com/pdf/kdd2011late.pdf). 2011.

[Uplift Model Evaluation with Ordinal Dominance Graphs](https://www.jmlr.org/papers/volume26/22-1455/22-1455.pdf). Journal of Machine Learning Research 26, 2025.

## Video

Watch the episode: [Uplift Modeling Explained: Who to Target With a Referral Bonus](https://youtu.be/A0HNAjo7P6g)

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)
- [Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)
- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
