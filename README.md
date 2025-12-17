
******Customer Churn Analysis & Prediction**
**Project Overview**
****
Customer churn is a major challenge for subscription-based businesses. This project focuses on analyzing customer behavior and developing machine learning models to predict customer churn and identify key factors contributing to customer attrition. The objective is to provide actionable insights that can help organizations improve customer retention strategies.
**
**Objectives****

Perform exploratory data analysis to understand churn patterns

Clean and preprocess customer data for modeling

Build and evaluate machine learning models for churn prediction

Identify key features influencing churn

Translate analytical results into business recommendations
**
**Dataset****

Telco Customer Churn Dataset

Source: Kaggle

Records: 7,043

Features: 21

Target Variable: Churn (Yes / No)

Key Attributes

Tenure

MonthlyCharges

TotalCharges

Contract

PaymentMethod

**Technologies Used**

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Google Colab

Exploratory Data Analysis

Exploratory analysis was conducted to identify trends and patterns related to customer churn, including:

Overall churn distribution

Churn variation across contract types

Relationship between customer tenure and churn

Impact of monthly charges on churn

**Key Findings**

Customers on month-to-month contracts exhibit significantly higher churn rates

Customers with shorter tenure are more likely to churn

Higher monthly charges are associated with increased churn probability

Long-term contracts reduce customer churn

Data Cleaning and Preprocessing

Converted TotalCharges to numeric format and handled missing values using median imputation

Removed non-predictive identifier columns

Applied one-hot encoding to categorical variables

Scaled numerical features using standardization

Used stratified train-test split to maintain class distribution

Machine Learning Models

Two supervised learning models were developed and evaluated:

**Logistic Regression**

Served as a baseline model

Provided interpretability for feature relationships

**Random Forest Classifier**

Captured non-linear feature interactions

Addressed class imbalance using class weighting

Provided feature importance for explainability

****Model Evaluation**
**
Models were evaluated using:

Precision

Recall

F1-score

ROC-AUC

The Random Forest model demonstrated superior performance and was selected as the final model.

**Feature Importance Analysis**

Feature importance analysis identified the following key drivers of churn:

Contract type

Customer tenure

Monthly charges

Payment method

These insights enable targeted business interventions.

**Results and Conclusion**

Random Forest outperformed Logistic Regression based on ROC-AUC

The model effectively identifies customers at high risk of churn

Feature importance analysis provides actionable insights for retention strategies

**Business Recommendations**

Promote long-term contracts to reduce churn

Provide targeted retention offers to new customers

Review pricing strategies for high-charge customers

Improve customer support and billing transparency

**How to Run the Project**

Upload Telco-Customer-Churn.csv to Google Colab

Open the project notebook

Execute all cells sequentially
