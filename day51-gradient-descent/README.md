# Day 51 — Gradient Descent

Building geometric and mathematical intuition for Batch Gradient Descent: manual step-by-step updates, a reusable `GDRegressor` class, and 2D/3D cost-surface animations.

## What's Inside

| File | Description |
| --- | --- |
| [gradient_descent_step_by_step.ipynb](gradient_descent_step_by_step.ipynb) | 24 code cells: fixes `m = 78.35` on 4 synthetic points and manually updates `b` over 3 iterations + 100-epoch loop |
| [gradient-descent-code-from-scratch.ipynb](gradient-descent-code-from-scratch.ipynb) | 13 code cells (+ Level 2 `Key Takeaways` & sklearn sanity check): simultaneous `(m, b)` updates in `GDRegressor` |
| [gradient-descent-animation(onlyb).ipynb](gradient-descent-animation%28onlyb%29.ipynb) | 17 code cells generating 1D optimization GIFs (`animation1`–`3.gif`) |
| [gradient-descent-animation(both-m-and-b).ipynb](gradient-descent-animation%28both-m-and-b%29.ipynb) | 10 code cells generating 2D `(m, b)` optimization GIFs (`animation5`–`7.gif`) |
| [gradient-descent-3d.ipynb](gradient-descent-3d.ipynb) | 11 code cells generating `cost_function.png`, `cost_function2.png`, and contour animation `animation8.gif` |

### Media Assets

- `cost_function.png` — 3D SSE cost surface over `(m, b)`.
- `cost_function2.png` — 3D cost surface overlaid with the gradient-descent trajectory.
- `animation1.gif` / `animation2.gif` / `animation3.gif` — 1D GD (`onlyb`): cost vs epochs, `b` vs epochs, and moving marker along cost-vs-`b` curve.
- `animation5.gif` / `animation6.gif` / `animation7.gif` — 2D GD (`both-m-and-b`): cost vs epochs, `b` vs epochs, and `m` vs epochs.
- `animation8.gif` — 2D contour plot with GD path over `(m, b)` across epochs.

*(Note: `animation.gif` and `animation4.gif` are commented out inside the notebooks and not saved in this folder.)*

## Key Concepts & Walkthrough

- SSE loss gradients for 1D regression:
  $$\frac{\partial L}{\partial b} = -2\sum (y_i - m x_i - b), \qquad \frac{\partial L}{\partial m} = -2\sum (y_i - m x_i - b)x_i$$
- Uses simultaneous updates computed from the current `(m, b)` before stepping with learning rate $\eta$ (`lr = 0.001, epochs = 50` reaches `m ≈ 28.16, b ≈ -2.30, R² ≈ 0.6344` vs OLS `m ≈ 28.13, b ≈ -2.27, R² ≈ 0.6345`).

## Interview Quick-Hits

- **Why divide the gradient by $n$ (MSE) instead of summing (SSE) in practice?** With SSE, gradient magnitude grows linearly with dataset size $n$, forcing you to re-tune the learning rate every time $n$ changes; MSE keeps step scales independent of $n$.
- **Too small vs too large learning rate:** Too small converges painfully slowly; too large overshoots the valley and diverges.
