# Day 49 — Regression Evaluation Metrics

Evaluating simple linear regression with MAE, MSE, RMSE, $R^2$, and Adjusted $R^2$—and testing how $R^2$ vs Adjusted $R^2$ react to noise vs informative features.

## What's Inside

| File | Description |
| --- | --- |
| [day49.ipynb](day49.ipynb) | 40 code cells computing 5 regression metrics + random-feature and correlated-feature experiments |
| `placement.csv` | Placement dataset (200 rows: `cgpa`, `package`) |

## Key Concepts & Walkthrough

- Fits `LinearRegression` on `placement.csv` (`test_size=0.2, random_state=2`).
- Computes `MAE`, `MSE`, `RMSE` (`np.sqrt(MSE)`), `R²` (`r2_score`), and Adjusted `R²`:
  $$R^2_{\text{adj}} = 1 - \frac{(1 - R^2)(n - 1)}{n - 1 - k}$$
- **Experiment 1 (`random_feature`):** Adds pure random noise as a 2nd column and compares $R^2$ vs Adjusted $R^2$ (Adjusted $R^2$ penalizes the uninformative feature).
- **Experiment 2 (`iq`):** Adds a synthetic correlated `iq` column and observes both metrics rise.

## Notes / Gotchas

- Cell 18 has a small print-label typo (`print("MSE", r2_score(y_test, y_pred))` — it prints the $R^2$ score labeled `"MSE"`).

## Interview Quick-Hits

- **MAE vs RMSE:** Both are in target units; RMSE penalizes large errors more heavily due to squaring, making it more sensitive to outliers than MAE.
- **Why use Adjusted $R^2$ instead of plain $R^2$?** Plain $R^2$ can never decrease on the training set when you add features—even random noise. Adjusted $R^2$ only increases if the new feature improves fit more than expected by chance.
- **Can $R^2$ be negative?** Yes, on test data (or a poorly constrained model), when predictions perform worse than always predicting $\bar{y}$.
