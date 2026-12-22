---
title: "Cold start in recommender systems is two problems: new items and new users — Igor Shalamov"
url: https://igorshalamov.com/writing/cold-start-new-items-new-users/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Cold start in recommender systems is two problems: new items and new users

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 December 2026, 1 min read.

A recommender meets two cold-start problems, and they need different fixes: a new item with no clicks yet, and a new user with no history. Schein, Popescul, Ungar and Pennock framed the item side at SIGIR 2002. A model trained only on ratings has nothing to say about an unrated item, so they combined content with collaborative data in one probabilistic model and recommended new items from their descriptions.

## New items: read the content

News makes the item side permanent, because most articles in a feed are hours old. In [his paper on news personalization](https://igorshalamov.com/research/news-personalization-ai/), Igor Shalamov uses a hybrid in which a BERT encoder turns each article into a vector and an LSTM summarizes the reader's recent clicks. The article side needs only text, so a story published a minute ago already has a vector the ranker can score. The same holds for the item tower of a [two-tower model](https://igorshalamov.com/writing/two-tower-model-explained/) when it is fed content features instead of an item ID.

The paper still lists cold start for brand-new articles as an open problem. The vector exists, but the model has not yet seen how readers react to this article, so its score rests on similarity to older ones.

## New users: fall back, then explore

The user side has no text to read. Until the first clicks arrive, the system needs a fallback list, such as recent popular items in the user's language, and a small exploration budget so the first sessions teach the model something. Each new click goes straight into the history encoder, so the user leaves the fallback after a handful of interactions. Exploration also protects against the [feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/) in which new users only ever see what is already popular.

## Sources

Andrew I. Schein, Alexandrin Popescul, Lyle H. Ungar, David M. Pennock. [Methods and metrics for cold-start recommendations](https://doi.org/10.1145/564376.564421). SIGIR 2002, pp. 253–260.

Igor Shalamov. [Personalization of news content using AI: architecture and efficiency of neural network systems](https://igorshalamov.com/research/news-personalization-ai/). European Journal of Technical and Natural Sciences, No. 4–5 (2025), pp. 18–29.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)
- [Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)
- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/cold-start-new-items-new-users/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
