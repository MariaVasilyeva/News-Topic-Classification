# Automated News Topic Classification

An end-to-end NLP project that assigns Russian-language news articles to one of eight topics. The workflow covers data collection from Lenta.ru, text cleaning, dataset preparation, comparison of TF-IDF classification pipelines, and preparation for external validation on Kaggle data.

The project was developed by **Maria Vasilyeva** as a course assignment and refactored into a portfolio-ready solution. The Russian version is available in [README_RU.md](README_RU.md).

## Objective

Automated topic tagging can reduce manual editorial work and support content search, recommendations, routing, and analytics. The model predicts one of eight topics:

| Target | Topic |
|---:|---|
| 0 | Russia |
| 1 | Economy |
| 2 | Law enforcement |
| 3 | Former USSR |
| 4 | Sports |
| 5 | Health |
| 7 | Travel |
| 8 | Science and technology |

The primary evaluation metrics are accuracy and macro F1. Macro F1 is included to monitor performance across all topics rather than only aggregate accuracy.

## Data

Articles were collected through the Lenta.ru search endpoint for the period from January 2024 through May 2026. The parser was adapted from a course example by Nikita Razuvaev and refactored with a persistent HTTP session, timeout handling, response validation, and short date windows.

The preparation pipeline:

1. removes duplicate article IDs and duplicate texts;
2. removes missing texts and articles shorter than 40 words;
3. removes URLs, line breaks, non-breaking spaces, photo labels, and common image-credit sources;
4. converts Unix timestamps to datetime values;
5. selects the eight target sections and maps source section codes to targets;
6. downsamples each class to the size of the smallest class.

| Stage | Articles |
|---|---:|
| Raw corpus in the latest run | 108,994 |
| Balanced modeling sample | 21,600 |
| Articles per class | 2,700 |

The endpoint can be updated, so a fresh collection may produce slightly different counts. Downsampling matches the course competition setup and makes class comparison straightforward, but it changes natural class priors. This is treated as a project limitation rather than a production-ready sampling strategy.

## Solution selection

TF-IDF was selected as a computationally efficient and interpretable representation for a medium-sized text corpus. Three pipelines were compared on the same 75/25 train/test split. The table is a snapshot of the completed run on 21,600 texts; the notebooks derive the winner dynamically when rerun:

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression + word TF-IDF | 0.9359 | 0.9352 |
| LinearSVC + word TF-IDF | 0.9444 | 0.9434 |
| **LinearSVC + word/character TF-IDF** | **0.9456** | **0.9445** |

LinearSVC with word and character n-grams was selected by macro F1. Its advantage over the word-only model is modest—0.0011 macro F1 and 0.0012 accuracy—so the gain should be confirmed with repeated or time-based validation. The exhaustive course Grid Search was removed from the portfolio version because it was computationally expensive and did not improve test performance.

Final model parameters:

- word TF-IDF with `ngram_range=(1, 2)`, `min_df=5`, `max_df=0.8`, and `max_features=50_000`;
- character TF-IDF with `ngram_range=(3, 4)`, `min_df=5`, `max_df=0.8`, and `max_features=50_000`;
- `LinearSVC(C=1, max_iter=1000, random_state=42)`.

## External validation and conclusions

An earlier submission based on the word-only LinearSVC achieved **0.74679 accuracy** on Kaggle. This historical score is not an external evaluation of the word+character model selected in the documented run. The currently selected pipeline still needs to be evaluated on Kaggle.

Likely contributors to the earlier gap are source- or period-specific vocabulary, a homogeneous training corpus, and class priors changed by downsampling. Therefore, the new local result is not sufficient evidence of deployment readiness.

Recommended next steps:

- evaluate the word+character submission on Kaggle;
- use time-based validation;
- evaluate on the natural class distribution;
- add articles from multiple news sources;
- inspect the confusion matrix and errors by topic;
- benchmark semantic embeddings or a Russian-language BERT model.

## Repository files

```text
.
├── .gitignore
├── README.md
├── README_RU.md
├── requirements.txt
├── news_topic_classification_en.ipynb
├── news_topic_classification_ru.ipynb
└── data/
    ├── README.md
    ├── raw/
    ├── processed/
    └── external/
```

Expected local data paths used by the notebooks:

```text
data/
├── raw/lenta_2024_2026_all.csv
├── processed/balanced_news.csv
└── external/
    ├── test_news.csv
    └── base_submission_news.csv
```

The datasets are excluded from Git because of their size. Their expected directories remain in the repository, and `data/README.md` documents each file.

## How to run

From the repository root, create an environment and install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook for the preferred language and run the cells in order. The default `DATA_MODE = "auto"` follows this sequence:

1. load `data/processed/balanced_news.csv` when it exists;
2. otherwise load and process `data/raw/lenta_2024_2026_all.csv`;
3. otherwise collect the Lenta.ru corpus and save both files locally.

The initial corpus collection can take a considerable amount of time. Set `DATA_MODE = "local"` to prohibit network requests or `"collect"` to force a fresh collection. Launching Jupyter from the repository root is recommended; the notebooks also search parent directories for `README.md` and `requirements.txt` to resolve the project path.
