# Day 21 — Bivariate & Multivariate Analysis

Visualizing relationships between pairs and groups of numerical and categorical features across classic datasets.

## What's Inside

| File | Description |
| --- | --- |
| [day21.ipynb](day21.ipynb) | 33 cells (26 code, 7 markdown) covering 7 plot families |
| `train.csv` | Titanic training dataset (891 rows, 12 columns) |

*Also loads seaborn built-in datasets: `tips`, `titanic`, `flights`, and `iris`.*

## Key Concepts & Walkthrough

- **Numerical–Numerical:** `sns.scatterplot` with `style='smoker'` and `size='size'` (`tips`), and `sns.lineplot` of total `passengers` by `year` (`flights`).
- **Numerical–Categorical:** `sns.barplot(x='pclass', y='age', hue='sex')`, `sns.boxplot(x='sex', y='age', hue='survived')`, and overlaid `sns.kdeplot` curves by survival status (`titanic`).
- **Categorical–Categorical:** `sns.heatmap(pd.crosstab(...), annot=True, fmt='d')`, grouped survival rates (`groupby('embarked')['survived'].mean() * 100`), and `sns.clustermap` on crosstabs and the `flights` month×year pivot table.
- **Multivariate overview:** `sns.pairplot(iris, hue='species')`.

## Interview Quick-Hits

- **Heatmap vs Clustermap:** A heatmap keeps row/column order fixed; a clustermap performs hierarchical clustering to group similar rows and columns together, surfacing patterns in large tables.
- **What does a `pairplot` trade off?** Great for inspecting pairwise separability and collinearity, but scales quadratically ($O(p^2)$) with feature count $p$ and becomes unreadable beyond ~8–10 columns.
