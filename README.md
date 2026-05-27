# Life Expectancy Prediction

A machine learning project that predicts life expectancy using health, economic, and social indicators from a real-world country-level dataset.

---

## Overview

Life expectancy is a key indicator of a population's overall health and development. This project explores how data science and regression techniques can uncover the relationships between various factors — such as disease prevalence, education, and economic conditions — and predict life expectancy with high accuracy.

---

## Objectives

- Perform Exploratory Data Analysis (EDA) on a real-world dataset
- Preprocess data by handling missing values, outliers, and categorical variables
- Build and compare multiple regression models with different feature selection strategies
- Evaluate model performance using MSE, R², and Adjusted R²
- Identify the most accurate and interpretable model

---

## Dataset

- **Source:** WHO Life Expectancy Dataset
- **Features:** Adult mortality, HIV/AIDS prevalence, BMI, schooling, income composition, and more
- **Target variable:** Life Expectancy (years)
- **Type:** Country-level observations with numerical and categorical variables

---

## Methodology

### Feature Selection Strategies
| Strategy | Description |
|---|---|
| Single Predictor | HIV/AIDS (highest correlation: -0.79) |
| Domain-Based | Adult Mortality, HIV/AIDS, Schooling, Income Composition, BMI |
| Full Feature Model | All available features after preprocessing |

### Models Implemented
- **Ordinary Least Squares (OLS)** — baseline model
- **Ridge Regression (L2)** — reduces overfitting by penalizing large coefficients
- **Lasso Regression (L1)** — performs implicit feature selection

### Preprocessing Pipeline
- Missing values: median imputation (numerical), mode imputation (categorical)
- Outlier treatment: IQR capping (Winsorization)
- Encoding: One-Hot Encoding for categorical variables
- Scaling: StandardScaler for numerical features

---

## Results

The **Domain-Based Feature Model** was selected as the final model, achieving the best balance between:
- High predictive performance
- Low number of features (5 predictors)
- Strong interpretability
- Good generalization on test data

---

## Tools & Technologies

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Jupyter Notebook / Google Colab

---

## Project Structure

```
Life-Expectancy-Prediction/
├── Life Expectancy Data.csv    # Dataset
├── regression_F.ipynb          # Main notebook (EDA, preprocessing, modeling)
├── RegressionReport.docx       # Full project report
└── README.md
```

---

## Team

Developed as part of the Data Science curriculum at the Faculty of Computers and Data Science, Alexandria University (2025–2026).
