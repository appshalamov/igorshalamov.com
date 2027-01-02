---
title: "Position bias: give the slot its own tower and drop it at serving — Igor Shalamov"
url: https://igorshalamov.com/writing/position-bias-shallow-tower/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Position bias: give the slot its own tower and drop it at serving

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 28 December 2026, 2 min read.

A click in a recommendation log mixes two causes: the user liked the item, and the item stood at the top of the list. A ranking model trained on such clicks learns to repeat the order of the previous model. Zhe Zhao and co-authors at Google described how they separate the two causes in the YouTube ranker at RecSys 2019.

## The side tower

The main model predicts how useful the video is to the user. Next to it sits a shallow tower that receives only features tied to selection bias, such as the position of the item, crossed with the device, because different devices show different position effects. The output of the tower is added to the final logit of the main model:

`training: logit = main(user, video) + bias(position, device)`

`serving: position is treated as missing`

During training, position is dropped from 10 percent of the examples, so that the model does not rely on it too heavily. The approach needs no random reshuffling of live results to estimate the bias.

## What the live test showed

The paper compares three ways to handle position by the change in an engagement metric on YouTube:

- position as an ordinary input feature: -0.07 percent;
- an adversarial loss that discourages the model from encoding position: +0.01 percent;
- the shallow tower: +0.24 percent.

These figures belong to one very large product. A smaller system should expect its own numbers and needs its own [A/B test](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/).

## The same problem on a referral screen

A list of friends to invite has a first row too, and the first row collects taps because it is first. When I design a [referral system as a recommender](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/), I would handle it in this order:

1. Write the position and the device to the log with every impression, next to the [features logged at serving time](https://igorshalamov.com/writing/log-features-at-serving-time/). They cannot be restored later.
2. Plot the tap rate by position. The drop combines relevance and bias, so the plot shows that a question exists and does not answer it.
3. Add the bias tower to the ranker and compare it with the current model on live users.

Position bias is also one of the ways a recommender ends up [learning from its own output](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/).

## Source

Z. Zhao, L. Hong, L. Wei, J. Chen, A. Nath, S. Andrews, A. Kumthekar, M. Sathiamoorthy, X. Yi, E. Chi. [Recommending What Video to Watch Next: A Multitask Ranking System](https://doi.org/10.1145/3298689.3346997). RecSys 2019.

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

Canonical page: https://igorshalamov.com/writing/position-bias-shallow-tower/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
