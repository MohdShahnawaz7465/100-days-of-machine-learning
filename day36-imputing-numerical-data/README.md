# Day 36 — Imputing Numerical Data

Comparing mean/median imputation and arbitrary-value imputation manually in pandas and via scikit-learn's `SimpleImputer` + `ColumnTransformer`.

## What's Inside

| File | Description |
| --- | --- |
| [mean-median-imputation.ipynb](mean-median-imputation.ipynb) | 28 cells (27 code, 1 md) checking variance, KDE, cov/corr, boxplots, and `SimpleImputer` |
| [arbitrary-value-imputation.ipynb](arbitrary-value-imputation.ipynb) | 22 cells (21 code, 1 md) imputing constants (`99`, `-1`, `999`) manually and via `SimpleImputer` |
| `titanic_toy.csv` | Titanic numerical subset (891 rows: `Age`, `Fare`, `Family`, `Survived`) |
| `titanic.csv` | Extra dataset copy present in folder (unused by both notebooks) |

## Key Concepts & Walkthrough

- Splits train/test before computing fill statistics (`mean`, `median`, or constant values).
- **Mean vs Median:** Evaluates how imputation shrinks variance, shifts KDE peaks, changes `cov()`/`corr()`, and creates artificial outliers on boxplots.
- **Arbitrary Value (`99`, `999`, `-1`):** Signals missingness directly to non-linear/tree models by placing missing observations at an extreme constant outside the natural range.
- Reproduces both approaches cleanly with `SimpleImputer(strategy='median' | 'mean' | 'constant', fill_value=...)` inside `ColumnTransformer` and inspects `.statistics_`.

## Interview Quick-Hits

- **Mean vs Median imputation:** Use **mean** when the feature is roughly symmetric; use **median** when skewed or containing outliers (median is robust to extreme values).
- **Why can arbitrary-value imputation hurt linear models?** Placing sentinel values like `999` distorts slopes, means, variance, and distances—it is mainly suited for tree models (or paired with a missing indicator for linear models).
