Credit-card-fraud-detection
Interactive Power BI dashboard for analyzing credit card fraud predictions, evaluating model performance, and identifying potentially fraudulent transactions.

Credit Card Fraud Detection Dashboard
Overview
An interactive Power BI dashboard built to analyze credit card fraud predictions, compare actual and predicted transaction classes, and evaluate model performance.
The dashboard helps identify potentially fraudulent transactions and understand where the predictions differ from actual outcomes.

Project Objective
To present credit card fraud prediction results through an interactive dashboard and make transaction patterns and model performance easier to understand.
This project focuses on dashboard development and analysis of the provided prediction dataset.

Tools Used
1. Microsoft Power BI
2. DAX
3. CSV Dataset

Dashboard Features
1. Key performance indicators for total transactions, actual fraud cases, predicted fraud cases, and correct predictions.
2. Model performance metrics: Accuracy, Precision, and Recall.
3. Average transaction amount by predicted status.
4. Distribution of genuine and fraudulent predictions.
5. Confusion matrix comparing actual and predicted classifications.
6. Table of transactions flagged as fraudulent, ordered by fraud probability.

Key Results
1. Total Transactions : 56,962
2. Actual Fraud Cases : 98
3. Predicted Fraud Cases : 107
4. Correct Predictions : 56,925
5. Accuracy : 99.94%
6. Precision : 78.50%
7. Recall : 85.71%

Key Observations
1. The dataset contains a highly imbalanced distribution of genuine and fraudulent transactions.
2. The predictions correctly classified 56,925 transactions.
3. The predictions identified 84 out of 98 actual fraudulent transactions.
4. The confusion matrix helps examine false positives and missed fraud cases.

Python Notebook

The Google Colab notebook containing the Python code used in this project
[View Creditcard.ipynb](Creditcard.ipynb)

Dashboard Preview

![Credit Card Fraud Detection Dashboard](dashboard.png)

Skills Demonstrated
- Data Cleaning and Analysis
- Python
- Power BI
- DAX
- Data Visualization
- Model Performance Evaluation
- Confusion Matrix Analysis

