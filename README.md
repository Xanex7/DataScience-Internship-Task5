# Titanic Survival Prediction – Machine Learning Pipeline

This project is part of my **Data Science with Python Internship – Task 5**.

## Project Objective
Build a complete machine learning pipeline for predicting Titanic passenger survival using Logistic Regression.

## Workflow
1. Data Loading
2. Data Cleaning & Preprocessing
3. Feature Encoding & Scaling
4. Logistic Regression Modeling
5. Performance Evaluation
6. Cross-Validation
7. Model Persistence

## Tools & Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

## Features Used
- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

## Preprocessing Steps
- Numeric missing values → Median imputation
- Categorical missing values → Most frequent imputation
- One-hot encoding for categorical features
- Standard scaling for numeric features

## Model
- Logistic Regression (max_iter=1000)

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC
- 5-Fold Cross-Validation

## Model Persistence
- Saved trained model as:
model.joblib

## Key Insights
- Logistic Regression provides a reliable baseline model
- Gender, passenger class, and fare strongly influence survival
- Cross-validation improves reliability of performance estimates
- Pipelines improve reproducibility and deployment readiness

## Future Improvements
- Hyperparameter tuning
- Additional feature engineering
- Random Forest / XGBoost comparison
- Probability calibration

## Author
Dhruv Ranawat  
Data Science Internship
