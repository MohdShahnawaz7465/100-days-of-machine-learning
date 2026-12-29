# Day 40 — Iterative Imputer (MICE Step-by-Step)

Manual, iteration-by-iteration walkthrough of Multivariate Imputation by Chained Equations (MICE) using `LinearRegression`—the core idea behind scikit-learn's `IterativeImputer`.

## What's Inside

| File | Description |
| --- | --- |
| [step-by-step.ipynb](step-by-step.ipynb) | 45 code cells manually stepping through iterations 0, 1, 2, and 3 |
| `50_Startups.csv` | Startups dataset (50 rows: `R&D Spend`, `Administration`, `Marketing Spend`, `State`, `Profit`) |

## Key Concepts & Walkthrough

- Takes the first 5 rows (scaled by `/ 10000` and rounded) of 3 numeric columns and injects missing entries.
- **Iteration 0:** Initializes missing entries with each column's mean (`df0`).
- **Iterations 1–3 (`df1`, `df2`, `df3`):** Loops over each column with missingness, temporarily masks its imputed cell, fits `LinearRegression` using the other two columns on complete rows, predicts the missing entry, and inspects convergence via `df2 - df1` and `df3 - df2`.

## Notes / Gotchas

- Contains **9 saved `AttributeError` outputs** from running on NumPy 2.x: ``AttributeError: `np.NaN` was removed in the NumPy 2.0 release. Use `np.nan` instead.`` Replace `np.NaN` with `np.nan` (or run under NumPy `<2.0`) to execute cleanly.

## Interview Quick-Hits

- **How does `IterativeImputer` differ from `KNNImputer`?** `IterativeImputer` models each feature with missing values as a regression function of the other features iteratively until convergence (default estimator: `BayesianRidge`); `KNNImputer` averages nearby rows.
- **What assumption does MICE rely on?** Typically MAR (Missing At Random)—and in scikit-learn, `IterativeImputer` is still marked experimental (`from sklearn.experimental import enable_iterative_imputer`).
