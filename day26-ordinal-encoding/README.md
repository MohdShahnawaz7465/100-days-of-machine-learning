# Day 26 — Ordinal Encoding & Label Encoding

Encoding ordered categorical input features with `OrdinalEncoder` and categorical target labels with `LabelEncoder`.

## What's Inside

| File | Description |
| --- | --- |
| [day26.ipynb](day26.ipynb) | 26 code cells practicing `OrdinalEncoder` and `LabelEncoder` |
| `customer.csv` | Customer review dataset (50 rows: `age`, `gender`, `review`, `education`, `purchased`) |
| `train.csv` | Extra dataset copy present in folder (unused by notebook) |
| `wine_data.csv` | Extra dataset copy present in folder (loaded briefly in cell 7) |

## Key Concepts & Walkthrough

- Slices `review` and `education` from `customer.csv` (ordered categorical inputs).
- Configures `OrdinalEncoder(categories=[['Poor', 'Average', 'Good'], ['School', 'UG', 'PG']])` so integer codes preserve semantic order (`0 < 1 < 2`).
- Uses `LabelEncoder()` strictly for the 1D target column `purchased` (`le.classes_`, `le.transform(y_train)`).

## Notes / Gotchas

- Cell 7 contains a stray `MinMaxScaler` snippet loading `wine_data.csv` from Day 25.
- Cell 15 has a saved `TypeError` (`ufunc 'isnan' not supported`) caused by running `oe.transform(X_train)` a second time after `X_train` had already been overwritten with encoded floats. Re-running from cell 11 cleanly avoids it.

## Interview Quick-Hits

- **Why not use `LabelEncoder` on input features `X`?** `LabelEncoder` is designed for 1D target vectors `y`, assigns arbitrary alphabetical order, and does not accept explicit category orderings or multi-column DataFrames—use `OrdinalEncoder` for ordered inputs and `OneHotEncoder` for nominal inputs.
