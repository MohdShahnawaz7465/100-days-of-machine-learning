# Day 42 — Outlier Removal Using Z-Score

Detecting and handling outliers on an approximately normal feature (`cgpa`) using the $\mu \pm 3\sigma$ Z-score rule via both trimming and capping.

> *Note: Day 41 is not present in this repository (skipped/no code folder).*

## What's Inside

| File | Description |
| --- | --- |
| [day42.ipynb](day42.ipynb) | 25 cells (23 code, 2 markdown) exploring Z-score bounds, trimming, and capping |
| `placement.csv` | Placement dataset (1,000 rows: `cgpa`, `placement_exam_marks`, `placed`) |

## Key Concepts & Walkthrough

- Inspects distributions of `cgpa` (near-normal) and `placement_exam_marks` (right-skewed, checking `.skew()`).
- Computes boundaries: $\text{upper} = \mu + 3\sigma$, $\text{lower} = \mu - 3\sigma$, plus explicit Z-score column `cgpa_zscore = (x - mean) / std`.
- **Trimming:** Drops rows where `|z| >= 3`.
- **Capping (Winsorization):** Clamps extreme values to `upper_limit` / `lower_limit` with nested `np.where` and verifies via `describe()`.

## Interview Quick-Hits

- **When is the Z-score method valid?** Only for **approximately normal (Gaussian)** distributions, where ~99.7% of values fall within $\pm 3\sigma$. For skewed distributions (like `placement_exam_marks`), prefer the IQR method (Day 43).
- **Trimming vs Capping:** Trimming removes outlier rows (loses data if many outliers); capping keeps dataset size intact while limiting leverage on mean/gradient-based models.
