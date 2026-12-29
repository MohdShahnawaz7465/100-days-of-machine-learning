# Day 24 — Standardization (Z-Score Scaling)

Scaling numerical features to zero mean and unit variance with `StandardScaler`, and measuring its effect on linear vs tree-based models and outliers.

> **Progress note (preserved from original readme):** **Day 23** was a theory lecture and was completed manually (no code folder).

## What's Inside

| File | Description |
| --- | --- |
| [day24.ipynb](day24.ipynb) | 39 cells (34 code, 5 markdown) demonstrating `StandardScaler` |
| `Social_Network_Ads.csv` | Ad-purchase dataset (400 rows; uses `Age`, `EstimatedSalary`, `Purchased`) |

## Key Concepts & Walkthrough

- **Formula:** $z = \frac{x - \mu}{\sigma}$ (applied column-wise using training set $\mu$ and $\sigma$).
- Splits into train/test **before** calling `scaler.fit(X_train)` and transforms both `X_train` and `X_test` to avoid data leakage.
- Compares `describe()` summaries (mean `0.0`, std `1.0`), scatter plots, and KDE distributions before and after scaling.
- **Model comparison:** `LogisticRegression` benefits noticeably from scaling, while `DecisionTreeClassifier` is scale-invariant.
- **Outlier experiment:** Appends extreme synthetic points (`Age = [5, 90, 95]`) and plots how outliers stay extreme after standardization (it rescales, does not compress or remove outliers).

## Interview Quick-Hits

- **Why fit `StandardScaler` only on `X_train`?** Fitting on the full dataset leaks test-set mean and standard deviation into training preprocessing.
- **Which algorithms require feature scaling?** Distance- and gradient-based models (`KNN`, `SVM`, `LogisticRegression`, `LinearRegression` with regularization, `PCA`, neural nets). Tree models (`DecisionTree`, `RandomForest`, `XGBoost`) split on thresholds and are unaffected by monotonic scaling.
- **Does standardization change distribution shape or remove outliers?** No—it only shifts and linearly rescales; skewness and relative outlier positions remain unchanged.
