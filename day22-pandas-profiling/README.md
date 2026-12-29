# Day 22 — Automated EDA (ydata-profiling)

Generating a full single-file interactive HTML EDA report (formerly `pandas-profiling`) with `ydata_profiling`.

## What's Inside

| File | Description |
| --- | --- |
| [day22.ipynb](day22.ipynb) | 10 cells (8 code, 2 markdown) installing and running `ProfileReport` |
| `output.html` | Pre-generated interactive HTML profiling report for Titanic (~2.69 MB) |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |

## Key Concepts & Walkthrough

- Loads `train.csv` and runs `prof = ProfileReport(df)` followed by `prof.to_file(output_file='output.html')`.
- Automates distributions, missing-value matrices, duplicates, correlations, and cardinality alerts.

## Notes / Gotchas

- Contains a saved `ImportError` in cell 3 (`Numba needs NumPy 2.3 or less. Got NumPy 2.4.`), followed by a `!pip install "numpy<2.4"` workaround cell and a Colab `google.colab.drive` cell from when it was run in Google Colab.
- `ydata-profiling` is listed as optional in the root `requirements.txt` because of its NumPy upper-bound constraint.

## Interview Quick-Hits

- **When is automated profiling helpful vs risky?** Fast for initial triage on small/medium tabular datasets, but slow/memory-heavy on huge or wide tables—and it never replaces domain-driven checks (target leakage, temporal ordering, train/test drift).
