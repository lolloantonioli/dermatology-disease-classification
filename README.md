# Dermatological Disease Classification

*Data-Centric AI Course*

This project explores how data analysis, preprocessing, and feature selection affect the classification of six dermatological diseases using clinical and histopathological attributes.

## Dataset

The [Dermatology Dataset](https://www.kaggle.com/datasets/olcaybolat1/dermatology-dataset-classification), accessed via Kaggle, contains:

- **366 patient records** and **34 predictive features**
- **6 disease classes**
- Clinical and histopathological attributes, mostly ordinal (0–3), plus age (numerical) and family history (binary)

## Approach

The notebook follows the **CRISP-DM** methodology:

1. **Data Understanding:** investigate missing values, class imbalance, correlations, feature–target associations, and PCA/t-SNE visualizations.
2. **Data Preparation:** apply stratified train/test splitting, median imputation and scaling for age, and class-weighted learning.
3. **Feature Selection:** compare all 34 features against Mutual Information-based SelectKBest and Sequential Forward Selection (SFS).
4. **Modeling & Evaluation:** tune Logistic Regression and Random Forest using GridSearchCV; inspect model coefficients, feature importance, and confusion matrices.

## Key Results

| Logistic Regression | Features | Test Macro-F1 |
|---|---:|---:|
| All Features | 34 | **0.953** |
| SFS | 8 | 0.933 |

**Takeaway:** SFS reduces the number of features by **76.5%** while retaining strong predictive performance, although the full-feature model performs best on the test set.

## Run the Notebook

Open the Jupyter notebook in **Google Colab** or a local Jupyter environment, install any required packages, and run the cells in order. The analysis uses Python, pandas, NumPy, scikit-learn, Matplotlib, and Seaborn.
