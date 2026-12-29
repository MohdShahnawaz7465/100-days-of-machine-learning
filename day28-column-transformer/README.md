# Day 28 — ColumnTransformer

Applying different preprocessing steps to different subsets of columns in a single, leak-free `ColumnTransformer`.

## What's Inside

| File | Description |
| --- | --- |
| [day28.ipynb](day28.ipynb) | 19 cells (17 code, 2 markdown) comparing manual concat vs `ColumnTransformer` |
| `covid_toy.csv` | Toy medical dataset (100 rows: `age`, `gender`, `fever`, `cough`, `city`, `has_covid`) |

## Key Concepts & Walkthrough

- **Manual approach ("aam zindagi"):** Fits `SimpleImputer` on `fever`, `OrdinalEncoder([['Mild', 'Strong']])` on `cough`, and `OneHotEncoder(drop='first', sparse_output=False)` on `gender`/`city` separately, then manually extracts `age` and joins arrays with `np.concatenate`.
- **`ColumnTransformer` approach ("Mentos zindagi"):** Packs all three transformers into one object with `remainder='passthrough'`, then calls `transformer.fit_transform(X_train)` and `transformer.transform(X_test)`.

## Interview Quick-Hits

- **What does `remainder='passthrough'` vs `'drop'` (default) do?** `'drop'` silently discards columns not listed in any transformer tuple; `'passthrough'` keeps them unchanged (here, `age`).
- **Why is `ColumnTransformer` essential for production ML?** It prevents column-order mistakes, keeps train/test transformations identical, and plugs straight into `Pipeline` and `GridSearchCV`.
