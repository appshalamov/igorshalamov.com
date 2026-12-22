---
title: "Automated replies need a reject option: when the model hands the message to a person — Igor Shalamov"
url: https://igorshalamov.com/writing/automated-replies-reject-option/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Automated replies need a reject option: when the model hands the message to a person

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 19 December 2026, 2 min read.

An automated reply system has three outcomes, not two: answer, stay silent, or hand the message to a person. The third one decides whether the system can be trusted. C. K. Chow described it for pattern recognition in 1970 as the reject option: a classifier that may decline to decide trades a lower error rate for a share of rejected inputs. Chow derived the optimal rule for that trade. Reject when the top class probability falls below a threshold, and set the threshold from the relative cost of an error and of a rejection.

## Where the threshold sits

In the [feedback automation](https://igorshalamov.com/writing/feedback-system-in-a-messenger/) I work on as AI Software Architect at Appvillis UAB, the developer of the Nicegram messenger, the threshold is the routing step. Every message is classified by topic, intent and sentiment, often by [one shared encoder with several heads](https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/). Messages the model reads with high confidence get an answer at once; the rest go to a person with the classification already attached, so the person starts from context instead of from zero.

## Design rules that follow

1. **The threshold is a cost decision, set per intent.** A wrong answer about a refund costs more than a wrong answer about changing a theme, so the two intents get different thresholds. One global threshold either sends too many easy messages to people or lets too many expensive mistakes through.
2. **Scores are calibrated first.** A threshold of 0.9 means something only if messages scored 0.9 are right about nine times in ten. Check this on held-out data with a reliability curve and fix it, for example with temperature scaling, before choosing thresholds.
3. **Two numbers are reported together.** The share of messages answered automatically and the error rate among those answers. Moving the threshold can improve either one on its own, so a report with only one of them says nothing.
4. **Rejections are training data.** Every message a person answers, and every draft a person edits, is a labelled example in exactly the region where the model is weakest.

## Source

C. K. Chow. [On optimum recognition error and reject tradeoff](https://doi.org/10.1109/TIT.1970.1054406). IEEE Transactions on Information Theory 16(1), 1970, pp. 41–46.

![Igor Shalamov](https://igorshalamov.com/press-kit/igor-shalamov-160.jpg)

[Igor Shalamov](https://igorshalamov.com/about/) is an AI systems architect who designs AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification. He founded Shalamov.io and publishes [research](https://igorshalamov.com/research/) on news personalization and AI-driven sales funnels.

## More notes

- [AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)
- [Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)
- [Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)
- [A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)
- [YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). All notes: [Writing](https://igorshalamov.com/writing/).

---

Canonical page: https://igorshalamov.com/writing/automated-replies-reject-option/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
