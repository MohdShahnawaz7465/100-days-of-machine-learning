# Day 20 — Univariate Analysis

Exploring individual categorical and numerical variables one column at a time using matplotlib, seaborn, and pandas summary stats.

## What's Inside

| File | Description |
| --- | --- |
| [day20.ipynb](day20.ipynb) | 18 cells (13 code, 5 markdown) covering categorical & numerical plots |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |

## Key Concepts & Walkthrough

- **Categorical columns:** `sns.countplot(df['Embarked'])` for raw frequencies and `df['Sex'].value_counts().plot(kind='pie', autopct='%.2f')` for proportions.
- **Numerical columns:** `plt.hist(df['Age'], bins=5)`, `sns.distplot(df['Age'])` (histogram + KDE), and `sns.boxplot(df['Age'])` for quartiles and outliers.
- **Quick stats:** `min()`, `max()`, `skew()`, and `mean()` on `Age`.

## Notes / Gotchas

- `sns.distplot()` is deprecated in newer seaborn versions; prefer `sns.histplot(..., kde=True)` or `sns.kdeplot()`.

## Interview Quick-Hits

- **When do you prefer a boxplot over a histogram?** Boxplots compactly expose median, IQR, and candidate outliers side-by-side across groups, while histograms show modality (bimodal/multimodal peaks) that boxplots hide.
- **What does `df['Age'].skew()` tell you?** Values near `0` are roughly symmetric; positive skew indicates a long right tail (mean > median), and negative skew indicates a long left tail.
