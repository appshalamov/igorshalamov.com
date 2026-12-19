---
title: "Two-tower models for candidate retrieval — Igor Shalamov"
url: https://igorshalamov.com/writing/two-tower-models-candidate-retrieval/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Two-tower models for candidate retrieval

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 November 2026, 1 min read.

A short note on a building block I use in recommendation and referral systems: the two-tower model.

One tower encodes the user, the other encodes the item (a post, a product, a person to invite). Both produce vectors in the same space. Retrieval becomes a nearest-neighbour search, which scales to millions of candidates.

## Why it matters for growth systems

- Item vectors can be computed in advance.
- The user vector updates with every action.
- A heavier ranking model then needs to look only at the top few hundred candidates.

Retrieval first, ranking second: most production recommenders follow this split.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)
- [An AI sales funnel needs compliance in its design](https://igorshalamov.com/writing/ai-sales-funnel-compliance-by-design/)
- [MIND: the public dataset that made news recommenders comparable](https://igorshalamov.com/writing/mind-dataset-news-recommendation/)
- [Recommendation System Design Interview: A Complete Answer in 6 Steps](https://igorshalamov.com/writing/recommendation-system-design-interview/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/two-tower-models-candidate-retrieval/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
