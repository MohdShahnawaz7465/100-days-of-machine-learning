# Day 31 — Power Transformer (Box-Cox & Yeo-Johnson)

Using `sklearn.preprocessing.PowerTransformer` to automatically learn power parameter $\lambda$ and make skewed numerical features more Gaussian-like.

## What's Inside

| File | Description |
| --- | --- |
| [day31.ipynb](day31.ipynb) | 21 code cells comparing raw, Box-Cox, and Yeo-Johnson transformations |
| `concrete_data.csv` | Concrete compressive strength dataset (1,030 rows, target: `Strength`) |

## Key Concepts & Walkthrough

- Establishes baseline `LinearRegression` R² (holdout & 5-fold `cross_val_score`) on raw features.
- Applies `PowerTransformer(method='box-cox')` (note: adds small offset `0.000001` where needed because Box-Cox requires strictly positive values) and checks R² + before/after distribution plots.
- Applies default `PowerTransformer()` (Yeo-Johnson), compares R² + plots, and prints a side-by-side DataFrame of `pt.lambdas_` vs `pt1.lambdas_`.

## Interview Quick-Hits

- **Box-Cox vs Yeo-Johnson:** Box-Cox only supports strictly positive values ($x > 0$); Yeo-Johnson generalizes the transform to handle zero and negative values directly.
- **Does `PowerTransformer` standardize by default?** Yes (`standardize=True` by default), applying zero-mean unit-variance scaling after the power transform.
