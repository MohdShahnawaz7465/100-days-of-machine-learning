# Day 52 — Types of Gradient Descent

Implementing all three gradient-descent variants from scratch on `load_diabetes` (`(442, 10)`) and comparing them against `sklearn.linear_model.LinearRegression` and `SGDRegressor`.

## What's Inside

| File | Description |
| --- | --- |
| [batch_gradient_descent.ipynb](batch_gradient_descent.ipynb) | 14 code cells (+ Level 2 upgrade): vectorized `GDRegressor` using full `X_train` each step (`epochs=1000, lr=0.5`) |
| [stochastic-gradient-descent-from-scratch.ipynb](stochastic-gradient-descent-from-scratch.ipynb) | 18 code cells (+ Level 2 upgrade): single-sample `SGDRegressor` (`epochs=40, lr=0.01`), timing, and comparison to sklearn `SGDRegressor` |
| [mini-batch-gradient-descent-from-scratch.ipynb](mini-batch-gradient-descent-from-scratch.ipynb) | 20 code cells (+ Level 2 upgrade): `MBGDRegressor` (`batch_size=int(353/50)=7, epochs=100, lr=0.01`) and sklearn `partial_fit` |
| [stochastic-gradient-descent-animation.ipynb](stochastic-gradient-descent-animation.ipynb) | 16 code cells with decaying learning-rate schedule generating the 3 SGD animation GIFs |

### Media Assets

- `stochastic_animation_line_plot.gif` — Regression line updating across SGD epochs.
- `stochastic_animation_contour_plot.gif` — Noisy SGD trajectory over the `(m, b)` loss contour.
- `stochastic_animation_cost_plot.gif` — Cost curve oscillating down across epochs.

## Key Concepts & Walkthrough

| Variant | Samples / Update | Convergence | Best For |
| --- | --- | --- | --- |
| **Batch GD** | All $n$ rows | Smooth, deterministic | Small/medium datasets that fit in RAM |
| **Stochastic GD (SGD)** | 1 random row | Noisy oscillation near minimum | Huge/streaming datasets; escaping shallow local minima |
| **Mini-Batch GD** | $b$ rows (e.g., 32–256) | Balanced speed & stability | Standard deep learning / large vectorized training |

## Notes / Gotchas

- In `mini-batch-gradient-descent-from-scratch.ipynb`, `intercept_der` divides by batch size (`np.mean`), while `coef_der` sums (`np.dot` without `/ batch_size`)—effectively multiplying the coefficient learning rate by `batch_size`.
- In `batch_gradient_descent.ipynb`, unaccelerated GD with `epochs=1000, lr=0.5` reaches a higher test `R²` (`0.4535`) than OLS (`0.4399`) while its collinear coefficients (`s1`, `s2`) are still far from the OLS solution—early stopping acts like implicit L2 shrinkage!
- In `stochastic-gradient-descent-from-scratch.ipynb`, cell 12 imports `sklearn.linear_model.SGDRegressor`, which shadows the custom class name defined in cell 7.

## Interview Quick-Hits

- **Why use a learning-rate schedule (`eta = t0 / (t + t1)`) with SGD?** Constant step sizes cause SGD to bounce around the minimum forever; decaying $\eta$ lets it take big steps early and settle smoothly later.
- **Why does feature scaling matter so much for GD?** Unscaled features stretch the loss contour into a narrow ellipse, forcing zig-zagging steps and slow convergence.
