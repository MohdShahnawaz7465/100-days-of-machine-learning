# Day 45 — Feature Construction and Feature Splitting

Engineering stronger tabular features on Titanic by combining related columns (`Family_size`, `Family_type`) and splitting structured text (`Name` -> `Title`, `Is_Married`).

## What's Inside

| File | Description |
| --- | --- |
| [day45.ipynb](day45.ipynb) | 30 cells (28 code, 2 markdown) evaluating constructed features and splitting passenger names |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |

## Key Concepts & Walkthrough

- **Feature Construction:** Computes baseline 20-fold CV `LogisticRegression` accuracy on `Age`, `Pclass`, `SibSp`, `Parch`, then combines `Family_size = SibSp + Parch + 1`, buckets via `myfunc` into `Family_type` (0 = alone, 1 = small, 2 = large), drops raw counts, and re-evaluates 20-fold CV accuracy.
- **Feature Splitting:** Parses Titanic `Name` strings (`Last, Title. First`) using `.str.split(', ', expand=True)[1].str.split('.', expand=True)[0]` to create `Title`, checks survival rates via `groupby('Title')['Survived'].mean()`, and creates an `Is_Married` flag.

## Interview Quick-Hits

- **How do you decide whether a newly constructed feature actually helps?** Compare out-of-fold CV scores before and after adding it (using the exact same folds/split), and verify it does not introduce target leakage.
- **Why does `Title` carry useful signal on Titanic?** It encodes a compact interaction of gender, age group (`Master` vs `Mr`), marital status (`Miss` vs `Mrs`), and social status (`Dr`, `Rev`, nobility).
