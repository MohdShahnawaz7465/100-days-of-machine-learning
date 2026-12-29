# Day 25 — Normalization (Min-Max Scaling)

Rescaling numerical features to the bounded `[0, 1]` range with `MinMaxScaler` on the Wine dataset.

## What's Inside

| File | Description |
| --- | --- |
| [day25.ipynb](day25.ipynb) | 16 code cells exploring and scaling `Alcohol` and `Malic acid` |
| `wine_data.csv` | Headerless Wine dataset (178 rows; columns `0, 1, 2` used as `Class label`, `Alcohol`, `Malic acid`) |

## Key Concepts & Walkthrough

- **Formula:** $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$.
- Plots KDE curves and a class-colored scatterplot (`Class label` 1/2/3) before scaling.
- Fits `MinMaxScaler()` on `X_train` only, transforms `X_train` and `X_test`, and compares `np.round(describe(), 1)` summaries plus side-by-side scatter and KDE plots.

## Interview Quick-Hits

- **Standardization vs Min-Max Normalization:** Standardization centers at 0 with unit variance (no fixed bounds, handles unbounded features better). Min-Max squeezes data into `[0, 1]` (useful for bounded inputs like pixel intensities `[0, 255]` or neural nets), but a single extreme outlier crushes all other points into a tiny sub-interval.
