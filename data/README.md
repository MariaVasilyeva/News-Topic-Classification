# Data directory

The notebooks create and use the following local files:

```text
data/
├── raw/lenta_2024_2026_all.csv
├── processed/balanced_news.csv
└── external/
    ├── test_news.csv
    └── base_submission_news.csv
```

Raw, processed, and competition datasets are intentionally excluded from Git because they can be large or have separate distribution terms. Empty subdirectories are retained so the expected layout is visible after cloning.

With `DATA_MODE = "auto"`, a notebook uses a local processed file first, then a local raw file, and otherwise collects the Lenta.ru corpus. The two external Kaggle files are optional and are only needed to recreate the submission.

---

Тетрадки используют следующую локальную структуру:

```text
data/
├── raw/lenta_2024_2026_all.csv
├── processed/balanced_news.csv
└── external/
    ├── test_news.csv
    └── base_submission_news.csv
```

Исходные, обработанные и конкурсные датасеты намеренно исключены из Git: они могут быть крупными или иметь отдельные условия распространения. Пустые подпапки сохранены, чтобы после клонирования была видна ожидаемая структура.

В режиме `DATA_MODE = "auto"` тетрадка сначала использует локальный обработанный файл, затем исходный CSV, а при их отсутствии собирает корпус Lenta.ru. Два внешних файла Kaggle опциональны и нужны только для повторного создания submission.
