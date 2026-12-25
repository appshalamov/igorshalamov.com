---
title: "Content filtering is a pipeline, not a blocklist — Igor Shalamov"
url: https://igorshalamov.com/writing/content-filtering-is-a-pipeline/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Content filtering is a pipeline, not a blocklist

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 21 November 2026, 1 min read.

Content filtering is part of my work at Appvillis UAB on the Nicegram messenger, and the main lesson is architectural.

A blocklist answers one question: does this text contain a forbidden word? A filtering pipeline answers several, in order:

1. language and format;
2. spam and automation signals;
3. classification of harmful categories;
4. context: who sent it, where, in reply to what;
5. a decision with a confidence score, and a path for appeals.

Each stage can be measured and improved on its own. That is what makes the system maintainable.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [CUPED: use pre-experiment data to shorten an A/B test](https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/)
- [Test a recommender on noisy clicks, not only on a clean test set](https://igorshalamov.com/writing/recommender-noise-robustness-test/)
- [Content filtering as a cascade: recall multiplies across stages](https://igorshalamov.com/writing/content-filtering-cascade-recall/)
- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/content-filtering-is-a-pipeline/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
