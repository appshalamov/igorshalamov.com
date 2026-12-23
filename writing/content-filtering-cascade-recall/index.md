---
title: "Content filtering as a cascade: recall multiplies across stages — Igor Shalamov"
url: https://igorshalamov.com/writing/content-filtering-cascade-recall/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Content filtering as a cascade: recall multiplies across stages

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 22 December 2026, 2 min read.

A content filter that runs a large model on every message spends most of its compute on messages that were plainly fine from the start. The usual answer is a cascade, the structure Paul Viola and Michael Jones made standard in their 2001 face detection paper: cheap stages first, each one clearing the easy cases, and the expensive classifier only on what is left.

## How the cascade looks in a messenger

I design content filtering for the Nicegram messenger as AI Software Architect at Appvillis UAB, and the cascade is how that work is organised: the [filtering pipeline](https://igorshalamov.com/writing/content-filtering-is-a-pipeline/) runs its stages in order of cost. A fast first pass clears messages that are plainly fine. A classifier, often [one shared encoder with several heads](https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/), reads the rest. The cases it cannot settle go to a person, the same [reject option](https://igorshalamov.com/writing/automated-replies-reject-option/) that automated replies use.

## Recall multiplies

The paper carries the number an AI systems architect has to plan around. The detection rate of a cascade is the product of the detection rates of its stages: Viola and Jones note that a ten-stage cascade with 0.99 at each stage reaches about 0.9, since 0.9910 is close to 0.9. In a content filter every stage that clears a message can miss a harmful one, so the misses add up along the path: `recall_total = recall_1 × recall_2 × … × recall_n`.

## Design rules that follow

1. **Each stage has its own recall target on harmful content**, measured on its own held-out set, drawn from the traffic that actually reaches that stage.
2. **Cheap stages are tuned to clear less rather than to miss more.** Sending an extra message to the classifier costs compute; clearing a harmful one costs the reason the filter exists.
3. **End-to-end recall is reported next to the per-stage numbers.** A filter can look good at every step and still lose a tenth of what it was built to catch.
4. **Human decisions flow back as labels** for the stage that passed the message on, which is where the model is weakest.

## Source

P. Viola, M. Jones. [Rapid object detection using a boosted cascade of simple features](https://doi.org/10.1109/CVPR.2001.990517). Proceedings of CVPR 2001, vol. 1, pp. I-511–I-518.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)
- [Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)
- [Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)
- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/content-filtering-cascade-recall/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
