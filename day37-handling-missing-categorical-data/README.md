# Day 37 — Handling Missing Categorical Data

Three strategies for missing values in categorical (and mixed numerical/categorical) columns: mode imputation, explicit `'Missing'` category imputation, and random-sample imputation.

## What's Inside

| File | Description |
| --- | --- |
| [frequent-value-imputation.ipynb](frequent-value-imputation.ipynb) | 23 code cells: mode fill in pandas & `SimpleImputer(strategy='most_frequent')` |
| [missing-category-imputation.ipynb](missing-category-imputation.ipynb) | 13 code cells: constant `'Missing'` label via pandas & `SimpleImputer(strategy='constant')` |
| [random-sample-imputation.ipynb](random-sample-imputation.ipynb) | 31 code cells: sampling non-null training values for `Age` (Titanic) and `GarageQual`/`FireplaceQu` (House Prices) |
| `train.csv` | Titanic dataset (891 rows, 12 columns) |

*Note: An empty 1-cell `Untitled.ipynb` previously in this folder was deleted during repo cleanup.*

## Key Concepts & Walkthrough

- **Most-frequent (mode):** Compares target distribution (`SalePrice`) for the dominant category vs missing rows before/after filling, then wraps in `SimpleImputer(strategy='most_frequent')`.
- **Missing category:** Replaces NaNs with `'Missing'` (`SimpleImputer(strategy='constant', fill_value='Missing')`) when missingness itself may carry signal or exceeds ~10%.
- **Random-sample imputation:** Replaces NaNs with values sampled randomly from `X_train[col].dropna()`, checks variance/distribution preservation, and demonstrates deterministic seeding per row (`random_state=int(observation['Fare'])`).

## Notes / Gotchas

- **Dataset path mismatch:** `frequent-value-imputation.ipynb` and `missing-category-imputation.ipynb` call `pd.read_csv('train.csv', usecols=['GarageQual', 'FireplaceQu', 'SalePrice'])`, and `random-sample-imputation.ipynb` calls `pd.read_csv('house-train.csv', ...)`. The `train.csv` inside this folder is the **Titanic** CSV, while the House Prices CSV (`house-train.csv`, 1,460 rows) is located in [`../day38-missing-indicator/house-train.csv`](../day38-missing-indicator/house-train.csv).

## Interview Quick-Hits

- **When does mode imputation fail?** When missingness is large (>10%) or the top category isn't overwhelmingly dominant—over-filling inflates the mode and biases downstream relationships.
- **Pros and cons of random-sample imputation:** Preserves variance and distribution shape well (great for linear models), but can distort covariance with other features and requires reproducible seeding (`random_state`) at inference time.
