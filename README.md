
# Ad Click Prediction Using Logistic Regression

## Project Overview

This project focuses on predicting whether a user will click on an online advertisement using Logistic Regression, a supervised machine learning classification algorithm.

The project is based on a business scenario involving AdVantage Analytics, a digital advertising platform aiming to improve its Click-Through Rate (CTR) by identifying users who are more likely to interact with advertisements.

The objective is to analyze historical user and advertisement data, identify factors influencing ad-click behavior, and build a predictive classification model to support data-driven advertising decisions.

## Business Problem

AdVantage Analytics faces challenges with its existing ad-serving approach, which frequently displays advertisements to users who are unlikely to interact with them.

This results in:
- Wasted advertising expenditure.
- Low Click-Through Rates (CTR).
- Reduced advertising effectiveness.
- Poor user experience.

A Logistic Regression model can help predict the probability of an ad click, allowing the platform to make more informed advertising decisions.

## Project Objectives

- Perform Exploratory Data Analysis (EDA) to understand user behavior and advertisement patterns.
- Identify important factors influencing ad-click behavior.
- Apply statistical hypothesis testing.
- Perform feature engineering and preprocessing.
- Build a Logistic Regression classification model.
- Evaluate model performance using classification metrics.
- Explore probability threshold tuning based on business requirements.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- SciPy
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding
- Data loading and inspection.
- Understanding data types and dimensions.
- Missing value and duplicate analysis.
- Descriptive statistical analysis.

### 2. Exploratory Data Analysis (EDA)
- Univariate and bivariate analysis.
- Numerical and categorical feature analysis.
- Target variable distribution.
- Outlier detection using the IQR method.
- Correlation analysis.
- Business insights and visualizations.

### 3. Data Preprocessing
- Missing value treatment.
- Numerical and categorical feature handling.
- One-Hot Encoding.
- Train-test split.
- Stratified sampling.

### 4. Statistical Hypothesis Testing
- Chi-Square Test of Independence.
- Mann-Whitney U Test.

### 5. Feature Engineering
- Creation of User Engagement Score.
- Peak Time Ad Flag.
- Repeat User Flag.
- Multicollinearity analysis using VIF.

### 6. Model Building
- Logistic Regression.
- Class imbalance handling using class weights.
- ColumnTransformer.
- Scikit-learn Pipeline.

### 7. Model Evaluation
- Confusion Matrix.
- Accuracy.
- Precision.
- Recall.
- F1-Score.
- Classification Report.

### 8. Probability & Threshold Tuning
- Understanding predicted probabilities.
- Using `predict_proba()`.
- Experimenting with different classification thresholds.
- Understanding the precision-recall trade-off.

## Model Performance

The Logistic Regression model achieved the following results on the test dataset using the default classification threshold:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 87.40% |
| Precision | 100% |
| Recall | 82.30% |
| F1-Score | 90.29% |

### Confusion Matrix

| | Predicted No Click | Predicted Click |
|---|---:|---:|
| Actual No Click | 576 | 0 |
| Actual Click | 252 | 1172 |

The model achieved perfect precision for the positive class but missed some actual ad clicks. This highlights the importance of evaluating recall alongside precision.

## Key Learnings

- Understanding the end-to-end Machine Learning workflow.
- Performing EDA and extracting business insights.
- Applying statistical hypothesis tests.
- Understanding feature engineering and multicollinearity.
- Handling missing values and categorical variables.
- Building preprocessing pipelines using Scikit-learn.
- Understanding Logistic Regression classification.
- Evaluating classification models.
- Understanding probability thresholds and business-driven predictions.

## Future Improvements

- Experiment with other classification algorithms.
- Perform hyperparameter tuning.
- Apply cross-validation.
- Explore different feature selection techniques.
- Optimize classification thresholds.
- Monitor model performance on new data.

## Repository Contents

- `Project - Logistic Regression AD_clicks.ipynb` – Complete project implementation and analysis.
- `README.md` – Project documentation.


