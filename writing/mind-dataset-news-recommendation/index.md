---
title: "MIND: the public dataset that made news recommenders comparable — Igor Shalamov"
url: https://igorshalamov.com/writing/mind-dataset-news-recommendation/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# MIND: the public dataset that made news recommenders comparable

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 17 December 2026, 2 min read.

Before 2020, news recommendation lacked a high-quality public benchmark, and many methods were developed on proprietary datasets that only one company could see. Two papers rarely measured the same thing, so nobody outside could check which architecture was better. MIND changed that. Wu et al. released it at ACL 2020 as a public benchmark built from the click logs of Microsoft News.

## What is in the dataset

As the paper's abstract describes it, MIND contains 1 million users and more than 160k English news articles. Each article has rich text: a title, an abstract and a body. The user side comes from click logs: which stories each reader opened. That pairing matters for news, where articles live for a short time and the text of a new story is often the only signal a model has about it.

## What the authors found

The authors took several news recommendation methods that had been developed on different proprietary datasets and ran them on MIND. Their conclusion is that performance depends most on two parts of a model: how well it understands the content of the news and how well it models the user's interests. Natural language processing techniques, including effective text representations and pre-trained language models, improved the results.

## How I used it

That finding is the design of my 2025 paper [Personalization of news content using AI: architecture and efficiency of neural network systems](https://igorshalamov.com/research/news-personalization-ai/). The hybrid model gives each of the two parts its own encoder: BERT reads the article, an LSTM reads the reader's sequence of interactions. On MIND it was compared with TextCNN, a bidirectional LSTM, BERT-base and matrix factorization. The paper reports Precision@5 of 0.78 and a CTR of 6.3% for the hybrid. Because the dataset is public, anyone can rerun the same baselines and check the comparison.

## Where the dataset stops

MIND is English-only and comes from one news service, so a model tuned on it still has to be tested on the language and the audience of the product where it will run. Clicks are implicit feedback: a click shows interest in a headline, not that the reader was satisfied with the story. My paper names multilingual data as one of its open limitations for the same reason.

## Sources

Fangzhao Wu, Ying Qiao, Jiun-Hung Chen, Chuhan Wu, Tao Qi, Jianxun Lian, Danyang Liu, Xing Xie, Jianfeng Gao, Winnie Wu, Ming Zhou. [MIND: A Large-scale Dataset for News Recommendation](https://doi.org/10.18653/v1/2020.acl-main.331). Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, 2020, pp. 3597–3606.

Igor Shalamov. [Personalization of news content using AI: architecture and efficiency of neural network systems](https://igorshalamov.com/research/news-personalization-ai/). European Journal of Technical and Natural Sciences, 2025.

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

Canonical page: https://igorshalamov.com/writing/mind-dataset-news-recommendation/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
