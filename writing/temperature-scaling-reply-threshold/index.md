---
title: "Calibrate the score before setting a threshold for automatic replies — Igor Shalamov"
url: https://igorshalamov.com/writing/temperature-scaling-reply-threshold/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Calibrate the score before setting a threshold for automatic replies

[Igor Shalamov](https://igorshalamov.com/about/), an AI systems architect and founder of Shalamov.io. 29 December 2026, 2 min read.

A sentiment model that reports 0.95 confidence may be right less often than that. If an automatic reply goes out on the strength of the 0.95, it inherits the gap. The gap can be measured, and in many cases one fitted number closes most of it.

## What was measured

Chuan Guo and co-authors compared the confidence of neural classifiers with their accuracy on held-out data (ICML 2017). They grouped predictions into 15 bins by confidence and averaged the difference between confidence and accuracy, a measure called expected calibration error. On three text datasets, before and after temperature scaling:

- movie review sentiment, two classes: 6.63 percent before, 1.84 after;
- 20 News, topic classification: 8.02 before, 4.11 after;
- Reuters, topic classification: 0.85 before, 0.91 after.

## What temperature scaling does

The classifier's raw outputs, the logits, are divided by one number T before the softmax: `softmax(z / T)`. T is fitted on a validation set by minimising the negative log-likelihood. With T above 1 the probabilities become less extreme. The largest logit stays the largest, so the predicted class does not change and neither does accuracy. For the sentiment dataset the validation set held 872 reviews.

## Where this sits in a reply system

I work on [feedback automation](https://igorshalamov.com/writing/feedback-system-in-a-messenger/) as AI Software Architect at Appvillis UAB, the developer of the Nicegram messenger. In a system of this kind the score decides who answers: above a threshold the reply goes out at once, below it [a person reads the message](https://igorshalamov.com/writing/automated-replies-reject-option/). The threshold is a promise about the error rate, and it holds only while the scores mean what they say. The order I would keep:

1. **Measure first.** The Reuters row shows a model that needed no correction. A reliability curve on recent labelled messages tells which case you have.
2. **Fit T on data the model has not trained on.** Scores on training examples are too confident to learn from.
3. **Choose thresholds after the correction.** A threshold picked on the old scores points to a different error rate once T is applied.
4. **Repeat after each retraining.** T belongs to one version of the model and is stored with it.

## What it does not fix

Temperature scaling is fitted on messages that look like the validation set. It says nothing about [questions outside the supported intents](https://igorshalamov.com/writing/out-of-scope-intent-detection/), which need their own test. An average over bins can also hide a badly calibrated region near the threshold, so I would read the bin around the threshold separately.

## Source

C. Guo, G. Pleiss, Y. Sun, K. Q. Weinberger. [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599). ICML 2017.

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

Canonical page: https://igorshalamov.com/writing/temperature-scaling-reply-threshold/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
