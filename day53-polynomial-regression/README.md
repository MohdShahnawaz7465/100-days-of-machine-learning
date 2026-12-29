# Day 53 — Polynomial Regression

Capturing non-linear relationships using `PolynomialFeatures` while keeping the model linear in its parameters—plus visualizing overfitting at extreme degree and 3D polynomial surfaces.

## What's Inside

| File | Description |
| --- | --- |
| [polynomial-regression.ipynb](polynomial-regression.ipynb) | 34 code cells covering 2D degree-2 fit, overfitting (`degree=350`), `SGDRegressor`, and 3D Plotly surfaces (`degree=30`) |

## Key Concepts & Walkthrough

- Generates synthetic quadratic data $y = 0.8x^2 + 0.9x + 2 + \varepsilon$ (`200` samples on `[-3, 3]`).
- Compares plain `LinearRegression` (underfit) against `PolynomialFeatures(degree=2, include_bias=True)` + `LinearRegression`, and inspects `poly.powers_`.
- Builds a `Pipeline([PolynomialFeatures, StandardScaler, LinearRegression])` helper `polynomial_regression(degree)` and demonstrates severe **overfitting** at `degree=350`.
- Fits a degree-2 polynomial with `SGDRegressor(max_iter=100)`.
- Extends to 2 input features (`x, y -> z`) with `PolynomialFeatures(degree=30)` and renders interactive 3D scatter + surface plots via `plotly.express` and `plotly.graph_objects`.

## Interview Quick-Hits

- **Is polynomial regression a linear or non-linear model?** **Linear**—because the prediction is linear in the learned weights $\beta$ (only the input features are non-linearly expanded into $x, x^2, xy, \dots$).
- **What is the curse of feature expansion?** With $p$ features and degree $d$, the number of polynomial terms grows as $\binom{p + d}{d}$ (combinatorial explosion!), quickly causing overfitting and high memory cost.
