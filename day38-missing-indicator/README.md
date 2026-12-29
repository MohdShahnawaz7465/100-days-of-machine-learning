# Day 38 — Missing Indicator & Automatic Imputer Selection

Adding binary missingness indicator columns (`MissingIndicator` / `add_indicator=True`) and tuning imputation strategies inside a full `Pipeline` via `GridSearchCV`.

## What's Inside

| File | Description |
| --- | --- |
| [missing-indicator.ipynb](missing-indicator.ipynb) | 26 code cells comparing `SimpleImputer` alone vs `MissingIndicator` vs `SimpleImputer(add_indicator=True)` |
| [automatically-select-imputer-parameters.ipynb](automatically-select-imputer-parameters.ipynb) | 18 code cells tuning numeric/categorical imputer strategies + `LogisticRegression` `C` with `GridSearchCV(cv=10)` |
| `house-train.csv` | House Prices training dataset (1,460 rows, 81 columns) |

## Key Concepts & Walkthrough

- **`missing-indicator.ipynb`:** Baseline `SimpleImputer` + `LogisticRegression`, then standalone `MissingIndicator()` creating `Age_NA`, and finally the concise `SimpleImputer(add_indicator=True)`.
- **`automatically-select-imputer-parameters.ipynb`:** Builds a `ColumnTransformer` with separate numeric (`SimpleImputer` + `StandardScaler`) and categorical (`SimpleImputer` + `OneHotEncoder(handle_unknown='ignore')`) sub-pipelines feeding `LogisticRegression`, then searches hyperparameters across 10-fold CV and inspects `grid_search.cv_results_` sorted by `mean_test_score`.

## Notes / Gotchas

- **Dataset path mismatch:** Both notebooks read `pd.read_csv('train.csv')` with **Titanic** columns (`Age`, `Fare`, `Survived`), whereas this folder stores `house-train.csv`. Point to `../day29-sklearn-pipelines/train.csv` (or copy `train.csv` locally) to re-run them.

## Interview Quick-Hits

- **When does a missing indicator improve accuracy?** When data is **not** MCAR (i.e., the *fact* that a value is missing is predictive of the target, e.g., an unreported medical test or income field).
- **Why tune imputers inside `GridSearchCV`?** Avoids guessing `mean` vs `median` or `most_frequent` vs `'Missing'` blindly—lets cross-validation select what maximizes the downstream metric without leakage.
