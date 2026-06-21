# Loan Default Prediction System

## Project Overview

The **Loan Default Prediction System** is a Machine Learning and Data Analytics project developed to analyze borrower information and identify factors that contribute to loan default risk. Financial institutions issue thousands of loans every year, and predicting whether a borrower may default is critical for reducing financial losses and improving credit risk management.

This project uses the **Lending Club Loan Dataset** from Kaggle and applies **Exploratory Data Analysis (EDA)**, **Linear Regression**, **Logistic Regression**, and **Interactive Dashboard Visualization** to understand borrower behavior and support data-driven lending decisions.

---

## Problem Statement

Banks and lending companies face significant risks when approving loans because some borrowers fail to repay them on time. Manual analysis of customer information is time-consuming, inefficient, and prone to errors.

Poor loan approval decisions can lead to:

* Increased Non-Performing Assets (NPAs)
* Financial losses
* Poor credit risk management
* Reduced profitability

An intelligent data-driven system is required to analyze borrower information, identify high-risk customers, and support better lending decisions.

---

## Objectives

### Data Collection

* Load real-world loan data from Kaggle.
* Understand dataset structure and attributes.

### Data Cleaning & Preprocessing

* Handle missing values.
* Convert data types.
* Encode categorical variables.
* Create derived features such as credit score and risk category.

### Exploratory Data Analysis (EDA)

* Analyze borrower demographics and loan characteristics.
* Study income, interest rates, loan amounts, and employment history.
* Identify patterns associated with loan default.

### Risk Analysis

* Categorize borrowers into:

  * Low Risk
  * Medium Risk
  * High Risk
* Identify potential defaulters.

### Predictive Modeling

* Build a Linear Regression model to predict loan amount.
* Build a Logistic Regression model to classify loan default status.

### Dashboard Development

* Create interactive visualizations using Plotly.
* Enable dynamic exploration of loan data.

### Business Insights

* Discover key factors influencing default behavior.
* Support better loan approval strategies.

---

## Dataset Information

### Dataset Source

Kaggle – Lending Club Loan Data

Dataset:
https://www.kaggle.com/datasets/wordsforthewise/lending-club

### Selected Features

| Column Name    | Description                   |
| -------------- | ----------------------------- |
| loan_amnt      | Loan amount                   |
| term           | Loan duration                 |
| int_rate       | Interest rate                 |
| annual_inc     | Annual income                 |
| emp_length     | Employment length             |
| home_ownership | Home ownership status         |
| purpose        | Loan purpose                  |
| grade          | Loan grade                    |
| credit_score   | Derived credit score          |
| loan_status    | Loan status (Target Variable) |

### Removed Features

* Address
* ZIP Code
* Customer IDs
* Detailed descriptions
* Highly sparse columns

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-Learn
* Google Colab

---

## Project Workflow

### 1. Data Collection

* Import dataset
* Load data into Pandas DataFrame

### 2. Data Preprocessing

* Handle missing values
* Convert data types
* Create derived credit score
* Generate default flag

### 3. Exploratory Data Analysis

* Summary statistics
* Default rate analysis
* Correlation analysis
* Risk category analysis

### 4. Data Visualization

Visualizations include:

* Loan Status Distribution
* Income Distribution
* Loan Grade Distribution
* Correlation Heatmap
* Risk Category Distribution
* Income vs Loan Amount Scatter Plot

### 5. Risk Analysis

Borrowers are classified as:

| Credit Score | Risk Category |
| ------------ | ------------- |
| 750+         | Low Risk      |
| 650–749      | Medium Risk   |
| Below 650    | High Risk     |

### 6. Linear Regression

Independent Variables:

* Annual Income
* Interest Rate
* Loan Term

Dependent Variable:

* Loan Amount

Evaluation Metric:

* R² Score

### 7. Logistic Regression

Features:

* Loan Amount
* Annual Income
* Interest Rate
* Loan Term
* Credit Score

Target:

* Default Flag

Evaluation Metrics:

* Accuracy Score
* Confusion Matrix

### 8. Dashboard Creation

Interactive dashboard developed using Plotly includes:

* Income vs Loan Amount
* Loan Distribution Analysis
* Default Comparison
* Interest Rate Trends
* Dynamic Filtering

---

## Expected Outcomes

The system helps financial institutions:

* Identify high-risk borrowers.
* Understand default patterns.
* Improve loan approval decisions.
* Reduce financial losses.
* Enhance credit risk management.

---

## Results

The project provides:

* Default rate analysis
* Risk categorization
* Correlation insights
* Loan amount prediction using Linear Regression
* Loan default classification using Logistic Regression
* Interactive business dashboard

---

## Future Enhancements

* Random Forest Classifier
* XGBoost Model
* Real-Time Risk Prediction
* Credit Score Integration
* Web-Based Dashboard Deployment
* Automated Loan Approval Recommendation System

---

## Conclusion

The Loan Default Prediction System demonstrates how Machine Learning and Data Analytics can help financial institutions assess borrower risk and improve lending decisions. By combining EDA, Regression Models, Risk Classification, and Dashboard Visualization, the system provides meaningful insights into borrower behavior and supports efficient credit risk management.
