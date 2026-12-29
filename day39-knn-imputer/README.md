# Day 39 — KNN Imputer

Multivariate imputation using `sklearn.impute.KNNImputer`, compared directly against univariate mean imputation (`SimpleImputer`) on Titanic.

## What's Inside

| File | Description |
| --- | --- |
| [day39.ipynb](day39.ipynb) | 12 code cells comparing `KNNImputer` vs mean `SimpleImputer` with `LogisticRegression` |
| `train.csv` | Titanic training dataset (891 rows; uses `Age`, `Pclass`, `Fare`, `Survived`) |

## Key Concepts & Walkthrough

- Splits `Age`, `Pclass`, `Fare` into train/test.
- Fits `KNNImputer(n_neighbors=3, weights='distance')` on `X_train` and evaluates `LogisticRegression` accuracy on `X_test`.
- Repeats with default `SimpleImputer()` (mean) for a direct side-by-side accuracy comparison.

## Interview Quick-Hits

- **How does `KNNImputer` compute distances when values are missing?** It uses **NaN-Euclidean distance**, scaling up the squared distance over observed shared coordinates proportionally to account for missing features.
- **Key trade-offs & gotchas:** Captures multivariate relationships better than mean/median, **but** is sensitive to feature scale (scale features first in real pipelines!), slower at inference time (must keep training rows), and degrades in high dimensions.
