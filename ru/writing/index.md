---
title: "Записи — Игорь Шаламов, архитектор ИИ-систем роста"
url: https://igorshalamov.com/ru/writing/
language: ru
author: Igor Shalamov
updated: 2026-12-13
---

# Записи

Заметки: Игорь Шаламов, архитектор ИИ-систем, основатель Shalamov.io, об архитектуре ИИ-систем роста: реферальные и рекомендательные системы, ИИ-автоматизация коммуникаций, семантический поиск и классификация. Записи публикуются на английском языке.

[Reciprocal rank fusion favours agreement, and an exact match can lose](https://igorshalamov.com/writing/reciprocal-rank-fusion-hybrid-search/)

1 января 2027. Reciprocal rank fusion объединяет поиск по словам и по векторам по местам в списках, общая шкала оценок не нужна. При k = 60 документ на 61-м месте в обоих списках обходит документ, первый только в одном; это важно для имён и кодов.

[Tune a nearest-neighbour baseline before trusting a neural recommender](https://igorshalamov.com/writing/simple-baselines-neural-recommenders/)

1 января 2027. Из 18 нейросетевых алгоритмов рекомендаций с ведущих конференций 7 удалось воспроизвести разумными усилиями, и 6 из них часто уступали простым эвристикам (Ferrari Dacrema и соавторы, RecSys 2019). Настроенный простой метод нужен в проекте с самого начала.

[Compute article vectors once: where a hybrid recommender can save time](https://igorshalamov.com/writing/hybrid-recommender-inference-time/)

31 декабря 2026. Гибрид BERT и LSTM тратил 0,12 секунды на рекомендацию, TextCNN 0,08. Текстовый кодировщик не зависит от читателя, поэтому векторы статей можно считать при публикации; цена — хранение и полный пересчёт после переобучения.

[Check the group sizes before reading an A/B test](https://igorshalamov.com/writing/sample-ratio-mismatch-referral-tests/)

30 декабря 2026. Несовпадение заданного и фактического деления пользователей может перевернуть вывод A/B-теста. Такое было примерно в 6 процентах экспериментов Microsoft (Fabijan и соавторы, KDD 2019). В тесте реферального бонуса первым стоит проверить антифрод-фильтр.

[In-batch negatives punish popular items, and one subtraction corrects it](https://igorshalamov.com/writing/two-tower-sampling-bias-correction/)

30 декабря 2026. Двухбашенная модель с отрицательными примерами из пакета занижает популярные объекты. Вычитание логарифма вероятности попадания в пакет подняло Recall@50 с 0,459 до 0,532 на корпусе из 10 миллионов видео YouTube (Yi и соавторы, RecSys 2019).

[Calibrate the score before setting a threshold for automatic replies](https://igorshalamov.com/writing/temperature-scaling-reply-threshold/)

29 декабря 2026. Порог автоответа читает оценку модели как вероятность. В работе Guo и соавторов (ICML 2017) один подобранный параметр снизил ошибку калибровки модели тональности с 6,63 до 1,84 процента без изменения точности; на Reuters поправка не понадобилась.

[Fine-tuning epochs can decide which model wins the comparison](https://igorshalamov.com/writing/fine-tuning-epochs-model-comparison/)

28 декабря 2026. При 3 эпохах дообучения BERT гибридная модель получила F1 0,68, при 10 эпохах 0,76, а BERT-base отдельно 0,70. Бюджет обучения нужно указывать в отчёте рядом с метрикой.

[Position bias: give the slot its own tower and drop it at serving](https://igorshalamov.com/writing/position-bias-shallow-tower/)

28 декабря 2026. Клик зависит и от объекта, и от его места в списке. YouTube учит влияние места отдельной маленькой башней и убирает его при выдаче; в живом тесте это оказалось лучше, чем позиция обычным признаком.

[Delayed conversions: a user who has not converted yet is not a negative](https://igorshalamov.com/writing/delayed-conversions-not-negatives/)

26 декабря 2026. Если считать каждого ещё не сконвертировавшегося пользователя отрицательным примером, модель занижает прогноз; если ждать полных данных, она устаревает. Chapelle (KDD 2014) моделирует саму задержку, и реферальной системе нужно то же различие в данных.

[Out-of-scope intent detection: the number missing next to accuracy](https://igorshalamov.com/writing/out-of-scope-intent-detection/)

26 декабря 2026. Классификатор может точно узнавать знакомые намерения и пропускать большинство чужих вопросов. Larson et al. (2019) измерили этот разрыв; системе автоответов нужна отдельная метрика: полнота по вопросам вне области.

[Log features at serving time, and train on the log](https://igorshalamov.com/writing/log-features-at-serving-time/)

25 декабря 2026. Обучающая выборка из сегодняшних таблиц содержит значения, которых у модели в момент решения не было. Запись признаков в момент ответа убирает этот разрыв; цена — хранение и ожидание истории для новых признаков.

[Wide & Deep: the model that lost offline and won the A/B test](https://igorshalamov.com/writing/wide-and-deep-offline-auc-vs-online/)

25 декабря 2026. В статье Wide & Deep глубокая модель проиграла базовой по офлайн-AUC и выиграла A/B-тест на 2,9%. Офлайн-метрика решает, что тестировать, а победителя выбирает живой тест.

[CUPED: use pre-experiment data to shorten an A/B test](https://igorshalamov.com/writing/cuped-variance-reduction-ab-tests/)

24 декабря 2026. CUPED вычитает из результата A/B-теста то, что было известно о пользователе до него. На Bing дисперсия упала примерно на 50%. У новых пользователей истории нет, и метод им не помогает.

[Test a recommender on noisy clicks, not only on a clean test set](https://igorshalamov.com/writing/recommender-noise-robustness-test/)

24 декабря 2026. В истории кликов есть случайные. В статье 2025 года 10% случайных взаимодействий стоили гибриду BERT и LSTM 5% точности, TextCNN 12%, матричной факторизации 15%.

[Content filtering as a cascade: recall multiplies across stages](https://igorshalamov.com/writing/content-filtering-cascade-recall/)

22 декабря 2026. Фильтр контента устроен как каскад: дешёвые ступени снимают очевидное, классификатор читает остальное, спорное решает человек. Полнота перемножается по ступеням, поэтому меряют каждую ступень и весь путь.

[AI in a sales funnel: build the data foundation before the pilot](https://igorshalamov.com/writing/ai-sales-funnel-data-before-pilots/)

21 декабря 2026. Путь внедрения из обзора Игоря Шаламова о воронках на ИИ ставит данные раньше пилотов: модели покупки, оттока и ценности клиента учатся на событиях, и пилот на несвязанных данных меряет данные, а не модель.

[Cold start in recommender systems is two problems: new items and new users](https://igorshalamov.com/writing/cold-start-new-items-new-users/)

21 декабря 2026. Новый объект и новый пользователь — разные задачи холодного старта. Объект получает вектор из текста, как в кодировщике статьи на BERT; пользователю нужен запасной список и немного исследования, пока не появятся первые клики.

[Qini curve vs uplift curve: checking an uplift model against random targeting](https://igorshalamov.com/writing/qini-curve-vs-uplift-curve/)

19 декабря 2026. Кривая Qini (Radcliffe) сравнивает модель uplift со случайным выбором. Кривая uplift считает близкую величину и может с ней расходиться; для реферального бонуса глубина, где Qini перестаёт расти, — граница бюджета.

[Automated replies need a reject option: when the model hands the message to a person](https://igorshalamov.com/writing/automated-replies-reject-option/)

19 декабря 2026. Системе автоответов нужен третий исход: передать сообщение человеку. Chow (1970) вывел оптимальное правило отказа; порог — решение о цене ошибки, его ставят по намерению на откалиброванных оценках.

[A recommender learns from what it showed: design the feedback loop](https://igorshalamov.com/writing/recommender-feedback-loop-exploration/)

18 декабря 2026. Рекомендательная система учится на кликах, которые сама вызвала. Chaney et al. (RecSys 2018) показали, что это делает поведение однороднее без роста пользы; исследовательские показы, логирование вероятностей и случайная контрольная группа держат петлю честной.

[YouTube split its recommender in two: candidate generation and ranking](https://igorshalamov.com/writing/youtube-two-stage-recommender-covington-2016/)

18 декабря 2026. Разбор статьи о рекомендациях YouTube (RecSys 2016): отбор кандидатов сужает миллионы роликов до сотен, ранжирование упорядочивает их по ожидаемому времени просмотра.

[An AI sales funnel needs compliance in its design](https://igorshalamov.com/writing/ai-sales-funnel-compliance-by-design/)

17 декабря 2026. По статье 2025 года об AI-воронках продаж: EU AI Act регулирует чат-ботов, сгенерированный контент и профилирование, поэтому требования закона закладываются в архитектуру воронки.

[MIND: the public dataset that made news recommenders comparable](https://igorshalamov.com/writing/mind-dataset-news-recommendation/)

17 декабря 2026. Разбор датасета MIND (ACL 2020): миллион пользователей и более 160 тысяч новостей Microsoft News; качество рекомендаций держится на понимании текста и интересов читателя.

[Recommendation System Design Interview: A Complete Answer in 6 Steps](https://igorshalamov.com/writing/recommendation-system-design-interview/)

5 декабря 2026. Ответ в шесть шагов для 45-минутного собеседования на примере видеоленты: цель и метрика, масштаб, схема конвейера, данные, оценка, риски и компромиссы.

[Collaborative Filtering vs Content Based Filtering: When to Use Each](https://igorshalamov.com/writing/collaborative-vs-content-based-filtering/)

5 декабря 2026. Контентная фильтрация показывает новый объект с первой минуты, но повторяется. Коллаборативная даёт открытия, но не видит новых объектов. Рабочие системы сочетают обе.

[Two Tower Model Explained: Recommendation Retrieval at Scale](https://igorshalamov.com/writing/two-tower-model-explained/)

29 ноября 2026. Двухбашенная модель для отбора кандидатов: башни пользователя и объекта, общее пространство, обучение на кликах, индекс ближайших соседей, Recall@K.

[How to Build a Referral Program That Brings Users Who Stay](https://igorshalamov.com/writing/how-to-build-a-referral-program/)

28 ноября 2026. Реферальная программа как система: атрибуция, награда за удержание, проверка на мошенничество, выбор момента и прирост против контрольной группы.

[How to Evaluate Recommendation Systems: Precision@K, nDCG and A/B Tests](https://igorshalamov.com/writing/how-to-evaluate-recommendation-systems/)

26 ноября 2026. Как оценивать рекомендательную систему: метрика на каждый слой, Precision@K, nDCG, разрыв офлайн и онлайн, A/B-тест с ограничителями.

[Semantic Search vs Keyword Search: How Embeddings Find Meaning](https://igorshalamov.com/writing/semantic-search-vs-keyword-search/)

25 ноября 2026. Семантический поиск против поиска по словам: эмбеддинги, индексы ближайших соседей, гибрид с BM25 и переранжирование.

[How to Build a Referral System That Works Like a Recommender](https://igorshalamov.com/writing/how-to-build-a-referral-system/)

25 ноября 2026. Реферальная система как рекомендательная: граф пользователей, отбор кандидатов, ранжирование, Precision@K и прирост против контрольной группы.

[Uplift modeling explained: pay the referral bonus only where it changes behaviour](https://igorshalamov.com/writing/uplift-modeling-explained/)

30 ноября 2026. Модель отклика платит тем, кто пригласил бы и так. Модель uplift ранжирует пользователей по тому, насколько бонус меняет их поведение, а кривая uplift это проверяет.

[News personalization with BERT and LSTM: one model for the article, one for the reader](https://igorshalamov.com/writing/news-personalization-bert-lstm/)

24 ноября 2026. BERT кодирует статью, LSTM по порядку читает историю читателя, слой ранжирования выбирает пять материалов. На MIND: Precision@5 0,78, CTR 6,3%.

[One pipeline for intent, sentiment and toxicity](https://igorshalamov.com/writing/one-pipeline-intent-sentiment-toxicity/)

21 ноября 2026. Один общий кодировщик текста и три небольшие головы: один проход, согласованные метки, отдельные пороги.

[Telegram Mini Apps as a recommendation surface](https://igorshalamov.com/writing/telegram-mini-apps-recommendation-surface/)

21 ноября 2026. Ссылка входа — признак для модели, первый экран — уже персональный, приглашение — в одном касании.

[How to measure personalization](https://igorshalamov.com/writing/how-to-measure-personalization/)

21 ноября 2026. Precision@5, CTR, покрытие, свежесть. Только CTR ведёт к кликбейту, только точность — к однообразию.

[Two-tower models for candidate retrieval](https://igorshalamov.com/writing/two-tower-models-candidate-retrieval/)

21 ноября 2026. Одна башня для пользователя, другая для объекта, общее пространство векторов. Сначала отбор кандидатов, потом ранжирование.

[Content filtering is a pipeline, not a blocklist](https://igorshalamov.com/writing/content-filtering-is-a-pipeline/)

21 ноября 2026. Список запретов проверяет слова. Конвейер фильтрации проверяет язык, спам, вредные категории и контекст и решает с оценкой уверенности.

[Real-time news classification: speed against accuracy](https://igorshalamov.com/writing/real-time-news-classification-speed-vs-accuracy/)

21 ноября 2026. Большая модель точнее, но медленнее. Быстрый первый проход, тяжёлая модель для спорных случаев, пороги уверенности.

[How a feedback system in a messenger works](https://igorshalamov.com/writing/feedback-system-in-a-messenger/)

21 ноября 2026. Приём, понимание, маршрутизация, ответ-черновик и обучение на каждой правке: пятый шаг делает систему системой роста.

[Semantic news search: from keywords to embeddings](https://igorshalamov.com/writing/semantic-news-search-keywords-to-embeddings/)

20 ноября 2026. Поиск по ключевым словам совпадает по словам, семантический — по смыслу. Для новостей самым трудным становится свежесть индекса.

[A referral system is a recommender system](https://igorshalamov.com/writing/referral-system-is-a-recommender-system/)

20 ноября 2026. Кто пригласит, кого и с каким сообщением: три задачи ранжирования вместо кнопки «пригласи друга».

[What is an AI growth system](https://igorshalamov.com/writing/what-is-an-ai-growth-system/)

20 ноября 2026. Класс систем, которые помогают продукту расти, обучаясь на поведении пользователей, и три слоя каждой такой системы.

Подписка: [RSS](https://igorshalamov.com/writing/feed.xml). Научные статьи, на которых основаны записи: [«Публикации»](https://igorshalamov.com/ru/research/).

---

Каноническая страница: https://igorshalamov.com/ru/writing/. Автор: Игорь Шаламов, архитектор ИИ-систем роста. Путеводитель по сайту для ИИ-ассистентов: https://igorshalamov.com/llms.txt
