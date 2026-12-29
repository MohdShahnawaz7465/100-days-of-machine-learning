# Day 27 — One-Hot Encoding

Encoding nominal categorical variables using pandas (`get_dummies`), scikit-learn (`OneHotEncoder`), `k-1` dummy dropping, and rare-category grouping.

## What's Inside

| File | Description |
| --- | --- |
| [day27.ipynb](day27.ipynb) | 23 cells (19 code, 4 markdown) comparing 4 OHE workflows |
| `cars.csv` | Used cars dataset (8,128 rows: `brand`, `km_driven`, `fuel`, `owner`, `selling_price`) |

## Key Concepts & Walkthrough

- **pandas:** `pd.get_dummies(df, columns=['fuel', 'owner'])` and `k-1` encoding via `drop_first=True`.
- **scikit-learn:** Splits train/test first, then fits `OneHotEncoder(drop='first', sparse_output=False, dtype=np.int32)` on `X_train[['fuel', 'owner']]` and transforms `X_test`, stacking back numeric columns with `np.hstack`.
- **High-cardinality handling:** Counts `df['brand'].value_counts()` and merges brands below a frequency `threshold` into `'uncommon'` before encoding.

## Interview Quick-Hits

- **Why prefer `OneHotEncoder` over `pd.get_dummies` in ML pipelines?** `pd.get_dummies` does not remember training categories, so unseen or missing categories in test/production produce mismatched column schemas. `OneHotEncoder` persists `categories_` and supports `handle_unknown='ignore'`.
- **What is the dummy variable trap (`drop='first'`)?** For linear models with an intercept, summing all $k$ one-hot columns equals `1` (perfect multicollinearity with the intercept column). Dropping one column removes redundancy. (Tree models and regularized linear models generally don't need `drop='first'`.)
