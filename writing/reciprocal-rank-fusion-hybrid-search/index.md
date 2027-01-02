---
title: "Reciprocal rank fusion favours agreement, and an exact match can lose — Igor Shalamov"
url: https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Reciprocal rank fusion favours agreement, and an exact match can lose

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 1 January 2027, 2 min read.

Hybrid search runs a keyword index and a vector index on the same query and has to merge two lists. Their scores cannot be added: BM25 has no upper limit, and cosine similarity stays between -1 and 1. Reciprocal rank fusion drops the scores and keeps the positions.

## The formula

Gordon Cormack, Charles Clarke and Stefan Buettcher described it at SIGIR 2009. Each list gives a document

`1 / (k + rank)`

and the contributions are summed. A document missing from a list gets nothing from it. The authors fixed `k = 60` in a pilot study and did not change it afterwards.

## How much k matters

In the pilot they merged 30 configurations of one search engine on a TREC collection. Mean average precision was:

- 0.2016 for the best single configuration;
- 0.2072 for fusion with k = 0;
- 0.2145 with k = 60;
- 0.2098 with k = 500.

The paper calls 60 near-optimal and the choice not critical. That was measured on 30 lists. A hybrid search usually has two, and there the constant has a visible side effect.

## Two lists and an exact match

Take a query with a product code. The keyword index puts the right document first, and the vector index does not return it at all. Its fused score is 1/61, about 0.0164. Another document sits at rank 61 in both lists. Its score is 2/121, about 0.0165, and it goes above the exact match. So does each document that both lists place at rank 61 or higher.

The arithmetic follows from the formula. How often it happens depends on the queries and on how deep the lists are: with 20 results from each index, a first place in one list still loses to anything that appears in both.

## What I would do about it

- **Route identifiers.** Codes, article numbers and exact names go to the keyword index, and its first result is kept at the top.
- **Re-rank after fusion.** Fusion then only has to keep the right document in the candidate list. A cross-encoder reads the query with each candidate and decides the order, as in [the two-stage search scheme](https://igorshalamov.com/writing/semantic-search-vs-keyword-search/).
- **Measure by query type.** An average over all queries hides this failure. Recall and the position of the right document should be read separately for queries with identifiers.

A smaller k gives more weight to first places. It is a setting to choose on your own labelled queries, and the value from 2009 is a starting point.

## Source

G. V. Cormack, C. L. A. Clarke, S. Buettcher. [Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods](https://doi.org/10.1145/1571941.1572114). SIGIR 2009.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)
- [Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)
- [Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)
- [In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)
- [Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
