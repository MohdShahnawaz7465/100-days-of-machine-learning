# Day 44 — Outlier Detection Using Percentiles

Applying percentile cutoffs (1st / 99th percentiles) for trimming and Winsorization (capping) on the `weight-height` dataset.

## What's Inside

| File | Description |
| --- | --- |
| [day44.ipynb](day44.ipynb) | 22 code cells applying percentile trimming and Winsorization to `Height` |
| `weight-height.csv` | Height/weight dataset (10,000 rows: `Gender`, `Height`, `Weight`) |

## Key Concepts & Walkthrough

- Explores `Height` with `describe()`, `sns.distplot`, and `sns.boxplot`.
- Computes symmetric tail bounds: `upper_limit = df['Height'].quantile(0.99)` and `lower_limit = df['Height'].quantile(0.01)`.
- **Trimming:** Keeps rows inside `[lower_limit, upper_limit]` (hardcoded `58.13` to `74.78` in the notebook).
- **Winsorization (capping):** Replaces values above/below the percentile cutoffs with the boundary values using `np.where` and re-plots distribution and boxplot.

## Interview Quick-Hits

- **Risk of blind percentile capping:** If a tail represents genuine high-value events (e.g., fraud spikes, VIP revenue), blindly clipping at the 99th percentile destroys the very signal you want to model. Always verify domain meaning—and compute caps strictly on `X_train` to prevent leakage.
