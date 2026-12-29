# Day 50 — Multiple Linear Regression

Extending linear regression to $p$ features: visualizing a fitted 3D regression plane and coding the closed-form Normal Equation from scratch.

## What's Inside

| File | Description |
| --- | --- |
| [multiple_linear_regression.ipynb](multiple_linear_regression.ipynb) | 17 code cells fitting `LinearRegression` on 2-feature synthetic data and plotting the 3D regression plane |
| [multiple_linear_regression_from_scratch.ipynb](multiple_linear_regression_from_scratch.ipynb) | 29 cells (+ Level 2 `Key Takeaways` & sklearn sanity check) implementing `MeraLR` via the Normal Equation on `load_diabetes` |

## Key Concepts & Walkthrough

- **`multiple_linear_regression.ipynb`:** Uses `make_regression(n_samples=100, n_features=2, noise=50)`, prints MAE/MSE/R², builds a `np.meshgrid`, and renders a 3D scatter + fitted surface plane (`plot_surface`).
- **`multiple_linear_regression_from_scratch.ipynb`:** Uses `sklearn.datasets.load_diabetes` (`(442, 10)`), prepends a bias column of `1`s via `np.insert(X_train, 0, 1, axis=1)`, and solves:
  $$\hat{\beta} = (X^T X)^{-1} X^T y$$
- Includes an `assert` sanity check confirming `MeraLR` matches `sklearn.linear_model.LinearRegression` on `coef_`, `intercept_`, predictions, and `R²` (`≈ 0.4399`).

## Interview Quick-Hits

- **When does $(X^T X)^{-1}$ fail or get slow?** It fails when $X^T X$ is singular (perfect multicollinearity or $p > n$) and scales roughly as $O(p^3)$ to invert. `sklearn`'s `LinearRegression` uses SVD / `scipy.linalg.lstsq` instead, and for very large $n$ or $p$ we use Gradient Descent or Ridge regularization.
