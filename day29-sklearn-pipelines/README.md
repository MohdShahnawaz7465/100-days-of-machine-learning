# Day 29 — Scikit-Learn Pipelines

Chaining imputation, encoding, scaling, and a classifier into a single serializable `Pipeline`—contrasted directly against managing separate pickled transformers manually.

## What's Inside

| File | Description |
| --- | --- |
| [titanic-without-using-pipeline.ipynb](titanic-without-using-pipeline.ipynb) | 22 code cells: manual imputation, OHE, `DecisionTreeClassifier`, and exporting 3 separate `.pkl` files |
| [predict-without-pipeline.ipynb](predict-without-pipeline.ipynb) | 5 code cells: loading individual `.pkl` files and manually assembling inference input |
| [titanic-using-pipeline.ipynb](titanic-using-pipeline.ipynb) | 33 cells (26 code, 7 md): end-to-end `Pipeline`, `cross_val_score`, `GridSearchCV`, and single `pipe.pkl` export |
| [predict-using-pipeline.ipynb](predict-using-pipeline.ipynb) | 2 code cells: training, pickling, and running inference through `pipe.pkl` |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |
| `pipe.pkl`, `clf.pkl` | Exported pipeline and classifier artifacts |
| `model/` | Contains `clf.pkl`, `ohe_sex.pkl`, and `ohe_embarked.pkl` |

## Key Concepts & Walkthrough

- Builds `trf1` (`SimpleImputer` for `Age` and `Embarked` by column index), `trf2` (`OneHotEncoder(handle_unknown='ignore')`), `trf3` (`MinMaxScaler`), and `trf5` (`DecisionTreeClassifier`) inside `Pipeline([...])`.
- Explains `Pipeline` (explicit step names) vs `make_pipeline` (auto-named steps), and similarly `ColumnTransformer` vs `make_column_transformer`.
- Runs 5-fold `cross_val_score(pipe, X_train, y_train, cv=5)` and tunes `trf5__max_depth` via `GridSearchCV`.
- Exports the whole workflow as one `pipe.pkl` so prediction requires only `pipe.predict(test_input)`.

## Notes / Gotchas

- The `without-pipeline` notebooks read/write `models/` (plural), while the saved artifacts in this repo are inside `model/` (singular). Re-running `titanic-without-using-pipeline.ipynb` creates `models/`.
- Be cautious with `pickle`: only load `.pkl` files you created yourself and keep `scikit-learn` versions aligned between save and load time.

## Interview Quick-Hits

- **How does `Pipeline` prevent data leakage during `GridSearchCV`?** Each CV fold fits every transformer strictly on that fold's training split and only calls `.transform()` on the validation split.
- **Why pass column indices (`[2]`, `[6]`) inside chained `ColumnTransformer`s?** Older steps return NumPy arrays without DataFrame column names (unless `set_output(transform='pandas')` is configured), so downstream transformers must index by position.
