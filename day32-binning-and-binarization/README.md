# Day 32 — Binning (Discretization) & Binarization

Converting continuous numerical features into discrete bins with `KBinsDiscretizer` and binary flags with `Binarizer`.

## What's Inside

| File | Description |
| --- | --- |
| [day32.ipynb](day32.ipynb) | 19 code cells covering `KBinsDiscretizer` (`quantile` & `kmeans`), `bin_edges_`, and `pd.cut` |
| [binarization.ipynb](binarization.ipynb) | 14 code cells engineering `family = SibSp + Parch` and applying `Binarizer` |
| `train.csv` | Titanic training dataset (891 rows) |

## Key Concepts & Walkthrough

- **Binning (`day32.ipynb`):** Applies `KBinsDiscretizer(n_bins=15, encode='ordinal', strategy='quantile')` via `ColumnTransformer` to `Age` and `Fare`, inspects `bin_edges_`, maps readable ranges via `pd.cut`, and tests `discretize(5, 'kmeans')` with `DecisionTreeClassifier` (10-fold CV).
- **Binarization (`binarization.ipynb`):** Combines `SibSp + Parch` into `family` and applies `Binarizer(copy=False)` (default threshold `0.0`: `0 -> 0` traveling alone, `>0 -> 1` with family), comparing `DecisionTreeClassifier` accuracy & 10-fold CV before/after.

## Notes / Gotchas

- In `day32.ipynb`, cells 14 and 15 compute `X_trf = trf.fit_transform(X)` but accidentally pass raw `X` instead of `X_trf` into `cross_val_score(...)`. Pass `X_trf` to measure the discretized CV score.

## Interview Quick-Hits

- **Compare the 3 `KBinsDiscretizer` strategies:** `uniform` (equal-width intervals), `quantile` (roughly equal sample counts per bin—handles skew well), and `kmeans` (1D k-means cluster centers—preserves natural groupings).
- **When does binning help vs hurt?** It can handle outliers, skewness, or let linear models capture non-linear bucket effects, but it discards fine-grained numeric precision and adds tuning choices (`n_bins`).
