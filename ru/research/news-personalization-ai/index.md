---
title: "Personalization of news content using AI: architecture and efficiency of neural network systems — Игорь Шаламов (2025)"
url: https://igorshalamov.com/ru/research/news-personalization-ai/
language: ru
author: Igor Shalamov
updated: 2026-12-13
---

# Personalization of news content using AI: architecture and efficiency of neural network systems

Научная статья: Игорь Шаламов, архитектор ИИ-систем, основатель Shalamov.io.

- **Автор:** [Игорь Шаламов](https://igorshalamov.com/ru/about/)
- **Журнал:** European Journal of Technical and Natural Sciences
- **Издатель:** Premier Publishing s.r.o.
- **Выпуск:** № 4–5 (2025), с. 18–29
- **Дата публикации:** 30 октября 2025
- **ISSN:** 2414-2352
- **Язык:** английский
- **DOI:** [10.29013/EJTNS-25-4.5-18-29](https://doi.org/10.29013/EJTNS-25-4.5-18-29)
- **Страница в журнале:** [ppublishing.org/archive/publication/1650-personalization-of-…](https://ppublishing.org/archive/publication/1650-personalization-of-news-content-using-ai-arch)
- **PDF:** [PDF на сайте издателя](https://ppublishing.org/media/uploads/journals/article/EJT-4.5-25_p18-29.pdf)

## Summary (in English)

**Problem.** News platforms publish far more than any reader can follow, so they must decide which stories each person sees. Matrix factorization, the usual baseline, handles article text and shifting interests poorly. The paper asks which neural architecture personalizes news best and proposes a hybrid that reads the text with BERT and models the reader's recent behaviour with an LSTM.

**Method.** Four models are compared on one task: TextCNN, a bidirectional LSTM, BERT-base and the hybrid, with matrix factorization as the classical baseline. In the hybrid, a BERT encoder turns each article into a vector, an LSTM encoder summarizes the reader's sequence of interactions, and a multilayer perceptron with cross-attention combines the two. Quality is measured with Precision@5, Recall@5, F1 and click-through rate (CTR), using 5-fold cross-validation.

**Data.** The experiments use the MIND news dataset (Microsoft News Dataset), split 80/20 into training and test sets, plus synthetic user profiles that add variety in demographics and interests. The user-satisfaction scores and the comparisons labelled A/B tests were produced in simulation, not with live readers.

**Result.** The hybrid scored best on every metric: Precision@5 0.78, Recall@5 0.75, F1 0.76 and CTR 6.3 percent. Against matrix factorization that is 43 percent more F1 and 66 percent more CTR. BERT-base was the strongest single model. When 10 percent random interactions were added as noise, the hybrid lost 5 percent of its precision, TextCNN 12 percent and matrix factorization 15 percent.

**Limitations.** The data is mostly English, so use on other languages is untested. The hybrid needs more computation than TextCNN (0.12 against 0.08 seconds per recommendation) and more memory. The paper also lists cold start for brand-new articles, drift in reader interests, filter bubbles and privacy as open problems.

**Who it is for.** Engineers and product teams building a news or content feed, and researchers who want a comparison of text-based, sequence-based and hybrid recommenders.

## Key findings

- The BERT and LSTM hybrid beat every baseline on Precision@5, Recall@5, F1 and CTR.
- Against matrix factorization, F1 rose from 0.53 to 0.76 and CTR from 3.8 to 6.3 percent.
- BERT-base (F1 0.70) was the strongest single model; TextCNN (F1 0.60) the weakest neural one.
- Fine-tuning BERT for 10 epochs instead of 3 raised the hybrid's F1 from 0.68 to 0.76.
- With 10 percent noise added, the hybrid kept most of its precision: a 5 percent drop, against 12 percent for TextCNN and 15 percent for matrix factorization.

## Аннотация

The rapid growth of digital information has made news content personalization a critical tool for addressing information overload and enhancing user engagement. This study investigates the architecture and efficiency of neural network systems for personalizing news content, focusing on a proposed hybrid model combining BERT for semantic text analysis and LSTM for modeling temporal user interactions. Using the MIND dataset, we compared the hybrid model against baseline architectures (TextCNN, LSTM, BERT-base) and traditional matrix factorization. The hybrid model achieved superior performance, with Precision@5 of 0.78, Recall@5 of 0.75, F1-score of 0.76, and a click-through rate (CTR) of 6.3%, outperforming baselines by up to 43% in F1-score and 66% in CTR. The model demonstrated robustness to noisy data and improved recommendations for cold-start scenarios. However, challenges such as computational complexity and applicability to multilingual datasets remain. The findings highlight the potential of hybrid neural architectures for real-world news personalization while underscoring the need to address ethical concerns, such as filter bubbles and privacy. Future research should explore multimodal data integration and lightweight models to enhance scalability and diversity in recommendations.

Аннотация в том виде, в каком она опубликована на странице журнала, на английском языке.

## Как цитировать

### APA

Shalamov, I. (2025). Personalization of news content using AI: architecture and efficiency of neural network systems. European Journal of Technical and Natural Sciences, (4–5), 18–29. https://doi.org/10.29013/EJTNS-25-4.5-18-29

### BibTeX

```
@article{shalamov2025personalization,
  author = {Shalamov, Igor},
  title = {Personalization of news content using AI: architecture and efficiency of neural network systems},
  journal = {European Journal of Technical and Natural Sciences},
  year = {2025},
  number = {4-5},
  pages = {18--29},
  issn = {2414-2352},
  publisher = {Premier Publishing s.r.o.},
  doi = {10.29013/EJTNS-25-4.5-18-29},
  url = {https://ppublishing.org/archive/publication/1650-personalization-of-news-content-using-ai-arch},
  language = {english}
}
```

## По теме

- [Все научные статьи](https://igorshalamov.com/ru/research/)
- [ИИ-системы роста](https://igorshalamov.com/ru/ai-growth-systems/)
- [Collaborative filtering vs content based filtering](https://igorshalamov.com/writing/collaborative-vs-content-based-filtering/)
- [How to evaluate recommendation systems: Precision@K, nDCG and A/B tests](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/)
- [How to measure personalization](https://igorshalamov.com/writing/how-to-measure-personalization/)

## Видео

Episode 008 of the AI growth systems channel covers the same split between content-based and collaborative methods that the hybrid model combines. Watch: [Collaborative Filtering vs Content Based Filtering: When to Use Each](https://youtu.be/M-zMOlCA648).

---

Каноническая страница: https://igorshalamov.com/ru/research/news-personalization-ai/. Автор: Игорь Шаламов, архитектор ИИ-систем роста. Путеводитель по сайту для ИИ-ассистентов: https://igorshalamov.com/llms.txt
