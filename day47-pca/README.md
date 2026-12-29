# Day 47 — Principal Component Analysis (PCA) Step-by-Step

Implementing PCA from scratch with NumPy (`StandardScaler` -> covariance matrix -> eigendecomposition -> projection onto top 2 eigenvectors) on a synthetic 3D dataset.

> *Note: Day 46 is not present in this repository (skipped/no code folder).*

## What's Inside

| File | Description |
| --- | --- |
| [pca_step_by_step.ipynb](pca_step_by_step.ipynb) | 13 code cells computing 3D → 2D PCA from scratch with 3D eigenvector arrows |

## Key Concepts & Walkthrough

- Generates synthetic 3D two-class data (`np.random.seed(23)`, `multivariate_normal`, 40 samples total) and visualizes it in 3D.
- **Step 1:** Mean-centers & scales features with `StandardScaler`.
- **Step 2:** Computes the $3 \times 3$ covariance matrix via `np.cov(...)`.
- **Step 3:** Extracts eigenvalues and eigenvectors via `np.linalg.eig(covariance_matrix)` and draws them in 3D using a custom matplotlib `Arrow3D(FancyArrowPatch)` helper.
- **Step 4:** Projects the 3D points onto 2 principal components (`np.dot(df.iloc[:, 0:3], pc.T)`) and scatters `PC1` vs `PC2` by class.

## Notes / Gotchas

- Cell 9 slices `pc = eigen_vectors[0:2]` (rows), whereas `np.linalg.eig()` returns eigenvectors as **columns**. Production code sorts eigenvalues descending (`idx = np.argsort(eigen_values)[::-1]`) and takes `eigen_vectors[:, idx[:2]].T`.

## Interview Quick-Hits

- **Why must you standardize before PCA?** PCA maximizes variance; without scaling, a feature measured in dollars dominates a feature measured in years regardless of information content.
- **Eigenvalue sorting caveat:** `np.linalg.eig()` is not guaranteed to return eigenvalues in descending order—production code sorts by `np.argsort(eigen_values)[::-1]` (or uses SVD via `np.linalg.svd`, which is what `sklearn.decomposition.PCA` uses for numerical stability).
- **Is PCA supervised or unsupervised?** Unsupervised—it maximizes total feature variance, not class separability (contrast with LDA).
