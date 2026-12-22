---
title: "YouTube split its recommender in two: candidate generation and ranking — Igor Shalamov"
url: https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# YouTube split its recommender in two: candidate generation and ranking

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 18 December 2026, 2 min read.

In 2016 Paul Covington, Jay Adams and Emre Sargin of Google described the YouTube recommender at the ACM Conference on Recommender Systems. The paper calls YouTube one of the largest and most sophisticated industrial recommendation systems in existence, and it is organised around one decision: the system is two separate deep neural networks, one for candidate generation and one for ranking.

## Two stages, two jobs

Candidate generation takes the user's history and context and narrows a corpus of millions of videos to a few hundred. Ranking then scores those few hundred with a much richer set of features and orders them for the screen. The paper presents this as the classic two-stage dichotomy of information retrieval. The reason is cost per item: the first stage looks at every video, so it has to be cheap, and the second sees only hundreds, so it can afford expensive features about the video, the user and their relationship.

## Watch time instead of clicks

The ranking model predicts expected watch time, trained with a weighted logistic regression in which clicked impressions are weighted by the time watched. The paper's argument is direct: ranking by click-through rate promotes videos that users click but do not finish, so a click alone is a weak label.

## Production lessons

- **Train on more than your own output.** Training examples come from all YouTube watches, including videos embedded on other sites, not only from watches the recommender produced. Otherwise the model only learns to repeat itself.
- **Model freshness explicitly.** Users prefer new uploads, but a model trained on past windows averages that away. Feeding the age of the training example as a feature lets the model learn the preference for fresh content.
- **Limit heavy users.** A fixed number of training examples per user keeps a small group of very active viewers from dominating the loss.
- **Predict the next watch.** Holding out a random watch leaks the future into the input; predicting the next watch from earlier ones matches how the system is used.

## Why it still matters

The split between retrieval and ranking is now the default answer in recommender design, and it is the core of a [recommendation system design interview](https://igorshalamov.com/writing/recommendation-system-design-interview/). Retrieval is often done with a [two-tower model](https://igorshalamov.com/writing/two-tower-models-candidate-retrieval/). I use the same structure when I design [AI growth systems](https://igorshalamov.com/writing/what-is-an-ai-growth-system/), including [referral systems](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/), where the inviter plays the user and possible invitees play the videos.

## Source

Paul Covington, Jay Adams, Emre Sargin. [Deep Neural Networks for YouTube Recommendations](https://doi.org/10.1145/2959100.2959190). Proceedings of the 10th ACM Conference on Recommender Systems (RecSys 2016).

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

Canonical page: https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
