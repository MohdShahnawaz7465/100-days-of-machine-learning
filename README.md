# 100 Days of Machine Learning

![Scope](https://img.shields.io/badge/Active_Scope-Days_15%E2%80%9353-blue)
![Folders](https://img.shields.io/badge/Active_Folders-36-brightgreen)
![Notebooks](https://img.shields.io/badge/Notebooks-53-orange)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

Hands-on Machine Learning practice repository covering **Days 15–53**: data ingestion, exploratory data analysis, feature engineering, missing-data imputation, outlier handling, PCA from scratch, linear/polynomial regression, and gradient descent (with 2D/3D visualizations and `sklearn` sanity-check assertions).

Every active day folder includes a concise `README.md` brief summarizing **what is actually inside its notebooks and datasets**, plus interview-ready talking points and honest notes on any quirks or dataset mismatches.

---

## Learning Source & Credit

This repository is built while studying from the **100 Days of Machine Learning** course by **CampusX (Nitish Singh)**:

- **YouTube Playlist:** [100 Days of Machine Learning — CampusX](https://youtube.com/playlist?list=PLKnIA16_Rmvbr7zKYQuBfsVkjoLcJgxHH)
- **Reference Repository:** [`campusx-official/100-days-of-machine-learning`](https://github.com/campusx-official/100-days-of-machine-learning)

All core curriculum structure, lecture problems, and classic sample datasets follow CampusX's course materials. This repository reflects my daily practice notebooks plus cleanup, standardized naming, per-folder interview briefs, top `Key Takeaways` notes, and `sklearn` verification assertions on the from-scratch regression implementations (`day48`, `day50`, `day51`, `day52`).

---

## Progress Tracker (Days 15–53)

| Phase | Days | Status | Folders | Notebooks |
| --- | --- | --- | ---: | ---: |
| Data Acquisition & Formats | 15–18 | ✅ Completed | 4 | 4 |
| Exploratory Data Analysis (EDA) | 19–22 | ✅ Completed | 4 | 4 |
| Feature Engineering & Preprocessing | 24–34 *(Day 23 theory)* | ✅ Completed | 11 | 15 |
| Handling Missing Data | 35–40 | ✅ Completed | 6 | 10 |
| Outliers & Feature Construction | 42–45 *(Day 41 skipped)* | ✅ Completed | 4 | 4 |
| Dimensionality Reduction (PCA) | 47 *(Day 46 skipped)* | ✅ Completed | 1 | 1 |
| Linear Regression & Gradient Descent | 48–53 | ✅ Completed | 6 | 15 |
| **Active Total** | **Days 15–53** | **36 / 36 active folders** | **36** | **53** |

> **Tracking notes:**
> - **Day 23** was a theory lecture completed manually (preserved from the original `day24-standardization` note; no code folder).
> - **Days 41 & 46** do not have code folders in this repository.
> - **Days 55–58** (`day55-regularized-linear-models`, `day56-lasso-regression`, `day57-elasticnet-regression`, `day58-logistic-regression`) are currently empty placeholder folders with no notebooks yet and are **not** counted as completed above (left untouched until cleaned up or populated).

---

## Gradient Descent Visual Previews

Generated directly from the visualization notebooks in [`day51-gradient-descent/`](day51-gradient-descent/README.md) and [`day52-types-of-gradient-descent/`](day52-types-of-gradient-descent/README.md):

| 3D Cost Surface + GD Path (`day51`) | 2D Contour Trajectory (`day51`) |
| :---: | :---: |
| ![3D cost function surface with gradient descent points](day51-gradient-descent/cost_function2.png) | ![Gradient descent contour animation](day51-gradient-descent/animation8.gif) |
| **SGD Line Fit Over Epochs (`day52`)** | **SGD Contour Trajectory (`day52`)** |
| ![SGD regression line animation](day52-types-of-gradient-descent/stochastic_animation_line_plot.gif) | ![SGD contour plot animation](day52-types-of-gradient-descent/stochastic_animation_contour_plot.gif) |
| **1D Cost vs Intercept `b` (`day51`)** | **SGD Cost Curve (`day52`)** |
| ![1D gradient descent cost vs b animation](day51-gradient-descent/animation3.gif) | ![SGD cost plot animation](day52-types-of-gradient-descent/stochastic_animation_cost_plot.gif) |

---

## Topic-Wise Notebook Index

### 1. Data Acquisition & Formats (Days 15–18)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 15 | [Working with CSV Files](day15-working-with-csv-files/README.md) | [working-with-csv-files.ipynb](day15-working-with-csv-files/working-with-csv-files.ipynb) | `pd.read_csv` params (`sep`, `encoding`, `converters`, `chunksize`, `parse_dates`) |
| 16 | [Working with JSON & SQL](day16-working-with-json-and-sql/README.md) | [day16_json_and_sql.ipynb](day16-working-with-json-and-sql/day16_json_and_sql.ipynb) | `pd.read_json` (local + API), `mysql.connector` + `pd.read_sql_query` |
| 17 | [API to DataFrame](day17-api-to-dataframe/README.md) | [day17_api_to_dataframe.ipynb](day17-api-to-dataframe/day17_api_to_dataframe.ipynb) | Paginated `requests.get`, `raise_for_status`, `to_csv` |
| 18 | [Web Scraping to DataFrame](day18-pandas-dataframe-using-web-scraping/README.md) | [day18.ipynb](day18-pandas-dataframe-using-web-scraping/day18.ipynb) | `BeautifulSoup` (`lxml`), `User-Agent`, multi-page scraping (`books.toscrape.com`) |

### 2. Exploratory Data Analysis (Days 19–22)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 19 | [Descriptive Stats & First-Pass EDA](day19-understanding-your-data-descriptive-stats/README.md) | [day19.ipynb](day19-understanding-your-data-descriptive-stats/day19.ipynb) | 7-step checklist: `shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr` |
| 20 | [Univariate Analysis](day20-univariate-analysis/README.md) | [day20.ipynb](day20-univariate-analysis/day20.ipynb) | Countplot, pie chart, histogram, distplot, boxplot, skewness |
| 21 | [Bivariate & Multivariate Analysis](day21-bivariate-analysis/README.md) | [day21.ipynb](day21-bivariate-analysis/day21.ipynb) | Scatter, bar, box, KDE, heatmap, clustermap, pairplot, lineplot |
| 22 | [Automated EDA (`ydata-profiling`)](day22-pandas-profiling/README.md) | [day22.ipynb](day22-pandas-profiling/day22.ipynb) | `ProfileReport` → pre-generated [`output.html`](day22-pandas-profiling/output.html) |

### 3. Feature Engineering & Preprocessing (Days 24–34)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 23 | *Theory lecture (no code folder)* | — | Completed manually (noted in original Day 24 readme) |
| 24 | [Standardization](day24-standardization/README.md) | [day24.ipynb](day24-standardization/day24.ipynb) | `StandardScaler`, `LogisticRegression` vs `DecisionTreeClassifier`, outlier effect |
| 25 | [Normalization](day25-normalization/README.md) | [day25.ipynb](day25-normalization/day25.ipynb) | `MinMaxScaler`, KDE & scatter before/after (`wine_data.csv`) |
| 26 | [Ordinal & Label Encoding](day26-ordinal-encoding/README.md) | [day26.ipynb](day26-ordinal-encoding/day26.ipynb) | `OrdinalEncoder` with explicit order, `LabelEncoder` for target `y` |
| 27 | [One-Hot Encoding](day27-one-hot-encoding/README.md) | [day27.ipynb](day27-one-hot-encoding/day27.ipynb) | `pd.get_dummies`, `k-1` dummy drop, `OneHotEncoder`, rare-brand grouping |
| 28 | [ColumnTransformer](day28-column-transformer/README.md) | [day28.ipynb](day28-column-transformer/day28.ipynb) | Manual `np.concatenate` vs single `ColumnTransformer(remainder='passthrough')` |
| 29 | [Scikit-Learn Pipelines](day29-sklearn-pipelines/README.md) | [titanic-without-using-pipeline.ipynb](day29-sklearn-pipelines/titanic-without-using-pipeline.ipynb)<br>[predict-without-pipeline.ipynb](day29-sklearn-pipelines/predict-without-pipeline.ipynb)<br>[titanic-using-pipeline.ipynb](day29-sklearn-pipelines/titanic-using-pipeline.ipynb)<br>[predict-using-pipeline.ipynb](day29-sklearn-pipelines/predict-using-pipeline.ipynb) | `Pipeline`, `make_pipeline`, `cross_val_score`, `GridSearchCV`, `pickle` export |
| 30 | [Function Transformer](day30-function-transformer/README.md) | [day30.ipynb](day30-function-transformer/day30.ipynb) | `FunctionTransformer` (`np.log1p`, `np.sin`), 10-fold CV comparison |
| 31 | [Power Transformer](day31-power-transformer/README.md) | [day31.ipynb](day31-power-transformer/day31.ipynb) | `PowerTransformer` (Box-Cox vs Yeo-Johnson), learned `lambdas_` |
| 32 | [Binning & Binarization](day32-binning-and-binarization/README.md) | [day32.ipynb](day32-binning-and-binarization/day32.ipynb)<br>[binarization.ipynb](day32-binning-and-binarization/binarization.ipynb) | `KBinsDiscretizer` (`quantile`, `kmeans`), `pd.cut`, `Binarizer` |
| 33 | [Handling Mixed Variables](day33-handling-mixed-variables/README.md) | [day33.ipynb](day33-handling-mixed-variables/day33.ipynb) | Splitting `number`, `Cabin`, `Ticket` with `to_numeric`, regex, `str.isdigit` |
| 34 | [Handling Date & Time](day34-handling-date-and-time/README.md) | [day34.ipynb](day34-handling-date-and-time/day34.ipynb) | `pd.to_datetime`, `.dt` accessors, weekend/semester flags, `timedelta64` |

### 4. Handling Missing Data (Days 35–40)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 35 | [Complete Case Analysis (CCA)](day35-complete-case-analysis/README.md) | [day35.ipynb](day35-complete-case-analysis/day35.ipynb) | `<5%` missing filter, retention check, before/after histograms & ratios |
| 36 | [Imputing Numerical Data](day36-imputing-numerical-data/README.md) | [mean-median-imputation.ipynb](day36-imputing-numerical-data/mean-median-imputation.ipynb)<br>[arbitrary-value-imputation.ipynb](day36-imputing-numerical-data/arbitrary-value-imputation.ipynb) | `SimpleImputer` (`mean`, `median`, `constant`), variance & cov/corr shifts |
| 37 | [Missing Categorical Data](day37-handling-missing-categorical-data/README.md) | [frequent-value-imputation.ipynb](day37-handling-missing-categorical-data/frequent-value-imputation.ipynb)<br>[missing-category-imputation.ipynb](day37-handling-missing-categorical-data/missing-category-imputation.ipynb)<br>[random-sample-imputation.ipynb](day37-handling-missing-categorical-data/random-sample-imputation.ipynb) | Mode fill, `'Missing'` constant category, random-sample imputation |
| 38 | [Missing Indicator & Auto-Selection](day38-missing-indicator/README.md) | [missing-indicator.ipynb](day38-missing-indicator/missing-indicator.ipynb)<br>[automatically-select-imputer-parameters.ipynb](day38-missing-indicator/automatically-select-imputer-parameters.ipynb) | `MissingIndicator`, `add_indicator=True`, `GridSearchCV(cv=10)` over imputers |
| 39 | [KNN Imputer](day39-knn-imputer/README.md) | [day39.ipynb](day39-knn-imputer/day39.ipynb) | `KNNImputer(n_neighbors=3, weights='distance')` vs mean `SimpleImputer` |
| 40 | [Iterative Imputer (MICE)](day40-iterative-imputer/README.md) | [step-by-step.ipynb](day40-iterative-imputer/step-by-step.ipynb) | Manual MICE iterations 0–3 using `LinearRegression` (`50_Startups.csv`) |

### 5. Outlier Handling & Feature Construction (Days 42–45)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 42 | [Outlier Removal (Z-Score)](day42-outlier-removal-using-zscore/README.md) | [day42.ipynb](day42-outlier-removal-using-zscore/day42.ipynb) | $\mu \pm 3\sigma$ bounds, trimming & capping on `cgpa` |
| 43 | [Outlier Removal (IQR Method)](day43-outlier-removal-using-iqr-method/README.md) | [day43.ipynb](day43-outlier-removal-using-iqr-method/day43.ipynb) | $Q_1 - 1.5\cdot\text{IQR}$ / $Q_3 + 1.5\cdot\text{IQR}$ on skewed marks |
| 44 | [Outlier Detection (Percentiles)](day44-outlier-detection-using-percentiles/README.md) | [day44.ipynb](day44-outlier-detection-using-percentiles/day44.ipynb) | 1st / 99th quantile trimming & Winsorization (`weight-height.csv`) |
| 45 | [Feature Construction & Splitting](day45-feature-construction-and-feature-splitting/README.md) | [day45.ipynb](day45-feature-construction-and-feature-splitting/day45.ipynb) | `Family_size`/`Family_type` (20-fold CV), splitting `Name` → `Title`, `Is_Married` |

### 6. Dimensionality Reduction (Day 47)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 47 | [PCA Step-by-Step](day47-pca/README.md) | [pca_step_by_step.ipynb](day47-pca/pca_step_by_step.ipynb) | `StandardScaler`, `np.cov`, `np.linalg.eig`, 3D eigenvector arrows, 2D projection |

### 7. Linear Regression & Gradient Descent (Days 48–53)

| Day | Topic & Folder Brief | Notebooks | Key Libraries / Concepts |
| :---: | --- | --- | --- |
| 48 | [Simple Linear Regression](day48-simple-linear-regression/README.md) | [simple_linear_regression_sklearn.ipynb](day48-simple-linear-regression/simple_linear_regression_sklearn.ipynb)<br>[simple_linear_regression_from_scratch.ipynb](day48-simple-linear-regression/simple_linear_regression_from_scratch.ipynb) ⭐ | `LinearRegression`, closed-form OLS `MeraLR` + `sklearn` assertion check |
| 49 | [Regression Metrics](day49-regression-metrics/README.md) | [day49.ipynb](day49-regression-metrics/day49.ipynb) | MAE, MSE, RMSE, $R^2$, Adjusted $R^2$, noise vs correlated feature experiments |
| 50 | [Multiple Linear Regression](day50-multiple-linear-regression/README.md) | [multiple_linear_regression.ipynb](day50-multiple-linear-regression/multiple_linear_regression.ipynb)<br>[multiple_linear_regression_from_scratch.ipynb](day50-multiple-linear-regression/multiple_linear_regression_from_scratch.ipynb) ⭐ | 3D fitted plane, Normal Equation `MeraLR` + `sklearn` assertion check |
| 51 | [Gradient Descent](day51-gradient-descent/README.md) | [gradient_descent_step_by_step.ipynb](day51-gradient-descent/gradient_descent_step_by_step.ipynb)<br>[gradient-descent-code-from-scratch.ipynb](day51-gradient-descent/gradient-descent-code-from-scratch.ipynb) ⭐<br>[gradient-descent-animation(onlyb).ipynb](day51-gradient-descent/gradient-descent-animation%28onlyb%29.ipynb)<br>[gradient-descent-animation(both-m-and-b).ipynb](day51-gradient-descent/gradient-descent-animation%28both-m-and-b%29.ipynb)<br>[gradient-descent-3d.ipynb](day51-gradient-descent/gradient-descent-3d.ipynb) | Manual iterations, 1D `GDRegressor` + `sklearn` check, 2D/3D cost animations |
| 52 | [Types of Gradient Descent](day52-types-of-gradient-descent/README.md) | [batch_gradient_descent.ipynb](day52-types-of-gradient-descent/batch_gradient_descent.ipynb) ⭐<br>[stochastic-gradient-descent-from-scratch.ipynb](day52-types-of-gradient-descent/stochastic-gradient-descent-from-scratch.ipynb) ⭐<br>[mini-batch-gradient-descent-from-scratch.ipynb](day52-types-of-gradient-descent/mini-batch-gradient-descent-from-scratch.ipynb) ⭐<br>[stochastic-gradient-descent-animation.ipynb](day52-types-of-gradient-descent/stochastic-gradient-descent-animation.ipynb) | Batch, Stochastic, and Mini-Batch GD from scratch + `sklearn` checks & GIFs |
| 53 | [Polynomial Regression](day53-polynomial-regression/README.md) | [polynomial-regression.ipynb](day53-polynomial-regression/polynomial-regression.ipynb) | `PolynomialFeatures`, overfitting (`degree=350`), `SGDRegressor`, 3D Plotly surface |

> ⭐ Indicates a **Level 2 upgraded from-scratch notebook** containing a top `Key Takeaways` summary and an automated `sklearn` sanity-check assertion cell at the bottom.

---

## Setup & Running Locally

```bash
# 1. Clone the repository
git clone https://github.com/MohdShahnawaz7465/100-days-of-machine-learning.git
cd 100-days-of-machine-learning

# 2. Create and activate a virtual environment (Windows PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# (macOS / Linux)
# python3 -m venv .venv && source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch JupyterLab
jupyter lab
```

**Good to know before running notebooks:**
- Open/execute each notebook with its **working directory set to its own `dayXX-*` folder** (default in JupyterLab) so relative CSV/JSON paths resolve cleanly.
- **Day 16 SQL cells:** Uncomment/install `mysql-connector-python` and start a local MySQL server with the sample `world` database.
- **Day 22 (`ydata-profiling`):** Uncomment `ydata-profiling` in `requirements.txt` (requires `numpy<2.4` due to `numba`).
- **Day 29 (`without-pipeline` notebooks):** Read/write `models/` (plural), while committed artifacts sit in `model/` (singular).
- **Days 37 & 38 dataset paths:** Some notebooks in `day37` read House Prices columns (`../day38-missing-indicator/house-train.csv`), and both notebooks in `day38` read Titanic `train.csv` (`../day29-sklearn-pipelines/train.csv`).
- **Day 40 (`step-by-step.ipynb`):** Uses deprecated `np.NaN`, which raises `AttributeError` on NumPy 2.0+; use `np.nan` (or NumPy 1.26.x).

---

## Roadmap (Upcoming & Missing Topics)

These topics are **not yet implemented** in this repo (clearly separated from completed Days 15–53).

### Remaining CampusX Playlist & Reference Topics
- [ ] **Regularized Linear Models (Days 54–57):** Ridge Regression (from scratch + gradient descent), Lasso Regression (feature selection & sparsity), ElasticNet *(empty folders `day55`–`day57` currently exist untouched)*
- [ ] **Logistic Regression & Softmax (Days 58–60+):** Sigmoid intuition, binary cross-entropy loss, polynomial decision boundaries, multiclass Softmax *(empty folder `day58` currently exists untouched)*
- [ ] **Classification Metrics:** Confusion matrix, precision, recall, F1, ROC-AUC, PR curves, threshold tuning
- [ ] **Random Forest (Day 65):** Bagging vs Random Forest, OOB score, feature importance
- [ ] **AdaBoost (Day 66):** Sample reweighting, weak learners, hyperparameter tuning
- [ ] **Gradient Boosting:** Step-by-step residual boosting for regression & classification
- [ ] **Stacking & Blending (Day 68):** Out-of-fold meta-learners vs holdout blending
- [ ] **K-Means Clustering:** Centroid updates, elbow method, inertia & silhouette score

### High-Priority Interview & Production Extras
- [ ] **Cross-Validation & Data Leakage:** Stratified/Group/TimeSeries K-Fold, nested CV, leakage traps across imputers/scalers/target encoding
- [ ] **Naive Bayes:** Gaussian, Multinomial, Bernoulli Naive Bayes & Laplace smoothing
- [ ] **Decision Trees (Deep Dive):** Entropy/Gini/variance reduction from scratch, cost-complexity pruning (`ccp_alpha`)
- [ ] **Support Vector Machines (SVM):** Hard/soft margin, hinge loss, kernel trick (RBF, poly), scaling sensitivity
- [ ] **Gradient Boosted Trees in Practice:** **XGBoost** & **LightGBM** (regularization, early stopping, categorical handling, histogram splits)
- [ ] **Model Explainability (SHAP):** Global vs local feature attributions, beeswarm/waterfall plots, interaction values
