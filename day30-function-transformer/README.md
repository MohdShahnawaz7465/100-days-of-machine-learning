# Day 30 — Function Transformer

Applying custom mathematical transforms (log, reciprocal, sin, etc.) via `FunctionTransformer` to reduce skewness and test impact on linear vs tree models.

## What's Inside

| File | Description |
| --- | --- |
| [day30.ipynb](day30.ipynb) | 25 code cells testing `np.log1p` and `np.sin` on Titanic `Age` and `Fare` |
| `train.csv` | Titanic training dataset (891 rows, usecols: `Age`, `Fare`, `Survived`) |

## Key Concepts & Walkthrough

- Visualizes skewness of `Age` and `Fare` (right-skewed).
- Compares `LogisticRegression` and `DecisionTreeClassifier` before and after `FunctionTransformer(func=np.log1p)` on holdout accuracy and 10-fold `cross_val_score`.
- Uses `ColumnTransformer([('log', FunctionTransformer(np.log1p), ['Fare'])], remainder='passthrough')` to transform only skewed `Fare`.
- Defines helper `apply_transform(transform)` to quickly plug in arbitrary functions (e.g., `np.sin`) and plot before/after distributions + CV accuracy.

## Notes / Gotchas

- Cell 3 fills missing `Age` values with the full-dataset mean before splitting; later cells show `SimpleImputer(strategy='mean')` fit on `X_train` (always fit imputers inside the split/pipeline to prevent leakage).

## Interview Quick-Hits

- **Why `np.log1p(x)` instead of `np.log(x)`?** `Fare` contains zeros (`log(0) = -inf`); `log1p(x) = log(1 + x)` maps `0 -> 0` safely and preserves numerical precision for small `x`.
- **Why does log transformation help `LogisticRegression` more than `DecisionTreeClassifier`?** Linear models assume roughly linear relationships in feature space and are pulled by long tails; trees are invariant to any strictly monotonic transform.
