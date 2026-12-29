# Day 19 — Understanding Your Data (Descriptive Stats)

A quick 7-question first-pass EDA checklist to inspect dataset size, types, missing values, duplicates, distributions, and linear correlations.

## What's Inside

| File | Description |
| --- | --- |
| [day19.ipynb](day19.ipynb) | 17 cells (10 code, 7 markdown) running the 7-step EDA check |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |

## Key Concepts & Walkthrough

1. **How big is the data?** `df.shape`
2. **What does the data look like?** `df.sample(6)` (avoids ordered bias of `.head()`)
3. **What are the column data types?** `df.info()`
4. **Are there missing values?** `df.isnull().sum()`
5. **Mathematical summary:** `df.describe()`
6. **Any duplicate rows?** `df.duplicated().sum()`
7. **Linear correlation with target:** `df.corr(numeric_only=True)['Survived']`

## Interview Quick-Hits

- **Why use `df.sample()` instead of only `df.head()`?** Sorted datasets can make the first rows unrepresentative of class distribution or missingness.
- **What does `df.corr()` miss?** Non-linear relationships and categorical associations—and Pearson correlation is sensitive to outliers.
