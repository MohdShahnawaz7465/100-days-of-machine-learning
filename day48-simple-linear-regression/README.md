# Day 48 — Simple Linear Regression

Fitting a univariate regression line (`package` from `cgpa`) both with scikit-learn's `LinearRegression` and from scratch using closed-form Ordinary Least Squares (OLS).

## What's Inside

| File | Description |
| --- | --- |
| [simple_linear_regression_sklearn.ipynb](simple_linear_regression_sklearn.ipynb) | 21 code cells using `sklearn.linear_model.LinearRegression`, plotting best-fit line & inspecting `m`, `b` |
| [simple_linear_regression_from_scratch.ipynb](simple_linear_regression_from_scratch.ipynb) | 17 code cells (+ Level 2 `Key Takeaways` & sklearn sanity check) implementing `MeraLR` closed-form OLS |
| `placement.csv` | Placement dataset (200 rows: `cgpa`, `package` in LPA) |

## Key Concepts & Walkthrough

- **Closed-form OLS equations:**
  $$m = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2}, \qquad b = \bar{y} - m\bar{x}$$
- Both notebooks use `train_test_split(..., test_size=0.2, random_state=2)` and produce identical parameters (`m ≈ 0.5580`, `b ≈ -0.8961`, prediction for `cgpa = 8.58` ≈ `3.8911`).
- `simple_linear_regression_from_scratch.ipynb` includes an `assert` sanity check verifying `MeraLR` matches `sklearn.linear_model.LinearRegression` to floating-point precision.

## Interview Quick-Hits

- **Why does `m` equal $\text{Cov}(X, y) / \text{Var}(X)$?** Setting $\frac{\partial \text{SSE}}{\partial m} = 0$ and $\frac{\partial \text{SSE}}{\partial b} = 0$ yields that exact ratio, and forces the regression line to pass through the centroid $(\bar{x}, \bar{y})$.
- **Extrapolation warning:** Notice `m * 100 + b ≈ 54.9` in `simple_linear_regression_sklearn.ipynb`—linear predictions outside the training CGPA range are mathematically valid but physically nonsensical.
