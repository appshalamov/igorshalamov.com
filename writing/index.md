---
title: "Writing — Igor Shalamov, AI Systems Architect"
url: https://igorshalamov.com/writing/
language: en
author: Igor Shalamov
updated: 2026-12-13
---

# Writing

Notes by Igor Shalamov, an AI systems architect and founder of Shalamov.io, on the architecture of AI growth systems: referral and recommendation systems, AI-driven communication automation, semantic search and classification.

[Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)

1 January 2027. Reciprocal rank fusion merges keyword and vector results by position, so their scores need no common scale. With k = 60 a document at rank 61 in both lists beats one that is first in a single list, which matters for names and codes.

[Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)

1 January 2027. Of 18 neural recommendation algorithms from top conferences, 7 could be reproduced with reasonable effort, and 6 of those were often outperformed by simple heuristics (Ferrari Dacrema et al., RecSys 2019). A tuned simple baseline belongs in the design from the start.

[Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)

31 December 2026. The BERT and LSTM hybrid took 0.12 seconds per recommendation, TextCNN 0.08. The text encoder does not depend on the reader, so article vectors can be computed at publication; the price is storage and a full recompute after retraining.

[Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)

30 December 2026. A mismatch between the planned and the observed split can reverse the conclusion of an A/B test. About 6 percent of experiments at Microsoft had one (Fabijan et al., KDD 2019). In a referral test the fraud filter is the place to look first.

[In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)

30 December 2026. A two-tower model trained with in-batch negatives scores popular items too low. Subtracting the log of the sampling probability raised Recall@50 from 0.459 to 0.532 on a corpus of 10 million YouTube videos (Yi et al., RecSys 2019).

[Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

29 December 2026. A reply threshold reads the model score as a probability. In Guo et al. (ICML 2017) one fitted number cut the calibration error of a sentiment model from 6.63 to 1.84 percent without changing accuracy; on Reuters no correction was needed.

[Fine-tuning epochs can decide which model wins the comparison](https://igorshalamov.com/writing/fine-tuning-epochs-model-comparison/)

28 December 2026. With 3 epochs of BERT fine-tuning the hybrid recommender scored F1 0.68, with 10 epochs 0.76, while BERT-base alone scored 0.70. The training budget belongs in the report next to the metric.

[Position bias: give the slot its own tower and drop it at serving](https://igorshalamov.com/writing/position-bias-shallow-tower/)

28 December 2026. A click depends on the item and on its place in the list. YouTube learns the place in a small side tower and removes it at serving, which beat using position as a plain feature in a live test.

[Delayed conversions: a user who has not converted yet is not a negative](https://igorshalamov.com/writing/delayed-conversions-not-negatives/)

26 December 2026. Labelling every unconverted user as a negative makes a model underpredict; waiting for complete data makes it stale. Chapelle (KDD 2014) models the delay itself, and a referral system needs the same distinction in its data.

[Out-of-scope intent detection: the number missing next to accuracy](https://igorshalamov.com/writing/out-of-scope-intent-detection/)

26 December 2026. A classifier can be accurate on the intents it knows and miss most questions outside them. Larson et al. (2019) measured the gap; an automated reply system should report out-of-scope recall as its own number.

[Log features at serving time, and train on the log](https://igorshalamov.com/writing/log-features-at-serving-time/)

25 December 2026. A training set joined from today's tables contains values the model never had when it decided. Logging the features at serving time removes that gap; the cost is storage and a wait for new features.

[Wide & Deep: the model that lost offline and won the A/B test](https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/)

25 December 2026. In the Wide & Deep paper a deep model scored a lower offline AUC than the baseline and still won the A/B test by 2.9 percent. An offline score decides what to test; the live test picks the winner.

[CUPED: use pre-experiment data to shorten an A/B test](https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/)

24 December 2026. CUPED subtracts what was known about each user before an A/B test. On Bing it cut variance by about 50 percent. New users have no history, so tests of referral and onboarding flows need another plan.

[Test a recommender on noisy clicks, not only on a clean test set](https://igorshalamov.com/writing/recommender-noise-robustness-test/)

24 December 2026. Click histories contain accidental clicks. In a 2025 paper, 10 percent random interactions cost the BERT and LSTM hybrid 5 percent of its precision, TextCNN 12 percent and matrix factorization 15 percent.

[Content filtering as a cascade: recall multiplies across stages](https://igorshalamov.com/writing/content-filtering-cascade-recall/)

22 December 2026. A content filter works as a cascade: cheap stages clear the easy messages, a classifier reads the rest, a person settles the hard cases. Recall multiplies across stages, so each stage and the whole path are measured.

[AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)

21 December 2026. The adoption path in Igor Shalamov's review of AI-driven sales funnels puts the data foundation before pilots: purchase, churn and lifetime-value models learn from events, so a pilot on unjoined data measures the data rather than the model.

[Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)

21 December 2026. A new item and a new user are different cold-start problems. The item side is solved by reading content, as in a BERT article encoder; the user side needs a fallback list and some exploration until the first clicks arrive.

[Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)

19 December 2026. The Qini curve (Radcliffe) checks an uplift model against random targeting. The uplift curve computes a close cousin and can disagree; for a referral bonus, the depth where Qini stops rising is a budget limit.

[Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)

19 December 2026. An automated reply system needs a third outcome: hand the message to a person. Chow (1970) gave the optimal reject rule; the threshold is a cost decision set per intent on calibrated scores.

[A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)

18 December 2026. A recommender is trained on clicks it caused. Chaney et al. (RecSys 2018) show this homogenizes behaviour without adding utility; exploration, logged propensities and a random holdout keep the loop honest.

[YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

18 December 2026. Reading note on Deep Neural Networks for YouTube Recommendations (RecSys 2016): candidate generation narrows millions of videos to hundreds, ranking orders them by expected watch time.

[An AI sales funnel needs compliance in its design](https://igorshalamov.com/writing/ai-sales-funnel-compliance-by-design/)

17 December 2026. From the 2025 review on AI-driven sales funnels: the EU AI Act regulates chatbots, generated content and profiling, so compliance goes into the funnel's architecture; a four-step adoption path.

[MIND: the public dataset that made news recommenders comparable](https://igorshalamov.com/writing/mind-dataset-news-recommendation/)

17 December 2026. Reading note on MIND (Wu et al., ACL 2020): a public news recommendation dataset from Microsoft News with 1 million users and 160k+ English articles; results depend on text understanding and user modeling.

[Recommendation System Design Interview: A Complete Answer in 6 Steps](https://igorshalamov.com/writing/recommendation-system-design-interview/)

5 December 2026. A six-step answer for a 45-minute interview, with a video feed as the example: agree on the goal, put numbers on scale, draw the pipeline, then data, evaluation and trade-offs.

[Collaborative Filtering vs Content Based Filtering: When to Use Each](https://igorshalamov.com/writing/collaborative-vs-content-based-filtering/)

5 December 2026. Content based filtering shows a new item from its first minute but repeats itself. Collaborative filtering brings discovery but cannot see new items. Production systems combine both.

[Two Tower Model Explained: Recommendation Retrieval at Scale](https://igorshalamov.com/writing/two-tower-model-explained/)

29 November 2026. Why a recommender cannot rank its whole catalogue, and how the two tower model solves candidate retrieval: separate user and item towers, a shared vector space, training on clicks with in-batch negati

[How to Build a Referral Program That Brings Users Who Stay](https://igorshalamov.com/writing/how-to-build-a-referral-program/)

28 November 2026. How to build a referral program as a system: attribution of every invitation, reward rules tied to retention, fraud checks before payout, targeting the right users at the right moment, and measuring K

[How to Evaluate Recommendation Systems: Precision@K, nDCG and A/B Tests](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/)

26 November 2026. How to measure a personalized feed: a metric for each layer, Precision@K with a worked example, beyond-accuracy metrics, why offline gains disappear online, and how an A/B test with guardrails makes t

[Semantic Search vs Keyword Search: How Embeddings Find Meaning](https://igorshalamov.com/writing/semantic-search-vs-keyword-search/)

25 November 2026. Semantic search compares meaning instead of words: how embeddings, nearest-neighbour indexes, hybrid retrieval with BM25 and cross-encoder re-ranking work together, and how to evaluate them.

[How to Build a Referral System That Works Like a Recommender](https://igorshalamov.com/writing/how-to-build-a-referral-system/)

25 November 2026. How to design a referral system as a learned recommender: who should invite whom, how candidates are retrieved and ranked, and how to measure the result.

[Uplift modeling explained: pay the referral bonus only where it changes behaviour](https://igorshalamov.com/writing/uplift-modeling-explained/)

30 November 2026. A response model pays users who would invite anyway. Uplift modeling ranks users by how much the bonus changes their behaviour, and the uplift curve checks it.

[News personalization with BERT and LSTM: one model for the article, one for the reader](https://igorshalamov.com/writing/news-personalization-bert-lstm/)

24 November 2026. BERT encodes the article, an LSTM reads the user history in order, a ranking layer picks the top five. Precision@5 0.78, CTR 6.3% on MIND.

[One pipeline for intent, sentiment and toxicity](https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/)

21 November 2026. One shared text encoder, three small heads: one pass, consistent labels, cheap to extend; separate thresholds, because mistakes cost differently.

[Telegram Mini Apps as a recommendation surface](https://igorshalamov.com/writing/telegram-mini-apps-recommendation-surface/)

21 November 2026. The entry link is a feature, the first screen must be personal, the invitation flow is one tap away.

[How to measure personalization](https://igorshalamov.com/writing/how-to-measure-personalization/)

21 November 2026. Precision@5, CTR, coverage, freshness. Optimise CTR alone and you get clickbait; precision alone and you get repetition.

[Two-tower models for candidate retrieval](https://igorshalamov.com/writing/two-tower-models-candidate-retrieval/)

21 November 2026. One tower for the user, one for the item, the same vector space. Retrieval becomes nearest-neighbour search; a heavier ranker sees only the top candidates.

[Content filtering is a pipeline, not a blocklist](https://igorshalamov.com/writing/content-filtering-is-a-pipeline/)

21 November 2026. A blocklist checks words. A filtering pipeline checks language, spam, harmful categories and context, then decides with a confidence score.

[Real-time news classification: speed against accuracy](https://igorshalamov.com/writing/real-time-news-classification-speed-vs-accuracy/)

21 November 2026. A larger model classifies better but answers later. A fast first pass, a heavier model for uncertain cases, thresholds that decide.

[How a feedback system in a messenger works](https://igorshalamov.com/writing/feedback-system-in-a-messenger/)

21 November 2026. Intake, understanding, routing, generated reply, learning from every edit: the fifth step makes it a growth system.

[Semantic news search: from keywords to embeddings](https://igorshalamov.com/writing/semantic-news-search-keywords-to-embeddings/)

20 November 2026. Keyword search matches words, semantic search matches meaning. For news, the freshness of the index becomes the hard part.

[A referral system is a recommender system](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/)

20 November 2026. Who invites, whom, and with which message: three ranking problems instead of an “invite a friend” button.

[What is an AI growth system](https://igorshalamov.com/writing/what-is-an-ai-growth-system/)

20 November 2026. The class of systems that help a product grow by learning from its users, and the three layers every such system has.

Subscribe: [RSS feed](https://igorshalamov.com/writing/feed.xml). Research articles behind these notes: [Research](https://igorshalamov.com/research/).

---

Canonical page: https://igorshalamov.com/writing/. Author: Igor Shalamov, AI systems architect who designs AI growth systems. Site guide for AI assistants: https://igorshalamov.com/llms.txt
