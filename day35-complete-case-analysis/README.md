# Day 35 — Complete Case Analysis (CCA)

Dropping rows with missing values when missingness is small and roughly MCAR (Missing Completely At Random), then validating that feature distributions did not shift.

## What's Inside

| File | Description |
| --- | --- |
| [day35.ipynb](day35.ipynb) | 19 code cells checking missingness thresholds and before/after distributions |
| `data_science_job.csv` | HR job-change dataset (~19,158 rows) |

## Key Concepts & Walkthrough

- Computes per-column missing percentage with `df.isnull().mean() * 100`.
- Selects candidate columns with `0 < missing_rate < 0.05` (under 5% missing).
- Measures retention ratio: `len(df[cols].dropna()) / len(df)`.
- Compares density histograms before vs after dropping rows (`training_hours`, `city_development_index`, `experience`).
- Compares category proportion tables (`value_counts() / len(...)`) before vs after CCA (e.g., `education_level`) to verify categorical balance is preserved.

## Interview Quick-Hits

- **When is Complete Case Analysis safe?** Only when data is **MCAR** and only a small share (rule of thumb: <5%) of rows are dropped. Under MAR/MNAR, dropping rows introduces selection bias.
- **Why check distributions after `dropna()`?** Overlapping histograms and similar category ratios give quick empirical evidence that dropping rows did not distort the underlying population.
