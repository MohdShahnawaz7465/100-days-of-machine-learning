# Day 43 — Outlier Removal Using IQR Method

Detecting and handling outliers on a right-skewed feature (`placement_exam_marks`) using the Interquartile Range (IQR) boxplot rule.

## What's Inside

| File | Description |
| --- | --- |
| [day43.ipynb](day43.ipynb) | 24 cells (21 code, 3 markdown) applying IQR trimming and capping with visual comparisons |
| `placement.csv` | Placement dataset (1,000 rows: `cgpa`, `placement_exam_marks`, `placed`) |

## Key Concepts & Walkthrough

- Checks skewness and plots `sns.boxplot(df['placement_exam_marks'])`.
- Computes quartiles: `Q1 = quantile(0.25)`, `Q3 = quantile(0.75)`, `IQR = Q3 - Q1`.
- Fences: $\text{lower} = Q_1 - 1.5 \cdot \text{IQR}$, $\text{upper} = Q_3 + 1.5 \cdot \text{IQR}$.
- Compares **trimming** vs **capping** (`np.where`) side-by-side with 2×2 distribution + boxplot panels.

## Interview Quick-Hits

- **Why does IQR work better than Z-score on skewed data?** Mean and std are pulled by extreme outliers themselves, masking or distorting Z-scores. Quartiles ($Q_1, Q_3$) are rank-based and robust to extreme tails.
- **How can you tune fence sensitivity?** `1.5 * IQR` is standard for mild outliers; `3.0 * IQR` targets extreme outliers only.
