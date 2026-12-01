# Customer Intelligence & Churn Prediction Platform

An end-to-end data engineering and machine learning project designed to analyse customer behaviour, predict customer churn, and generate actionable business insights.

## Project Overview

Customer churn is a major challenge for subscription-based businesses. Understanding why customers discontinue their services can help organisations improve customer retention and make better business decisions.

This project aims to develop an integrated analytics platform that processes customer data, identifies churn patterns, builds predictive machine learning models, and presents insights through an interactive dashboard.

## Project Objectives

- Build an end-to-end data ingestion and transformation pipeline.
- Implement a Lakehouse architecture using the Medallion approach.
- Process and analyse customer data using Python, SQL and PySpark.
- Develop machine learning models to predict customer churn.
- Evaluate model performance using appropriate classification metrics.
- Create an interactive Power BI dashboard.
- Translate analytical findings into actionable business recommendations.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Data Processing | Pandas, PySpark |
| Data Engineering | Microsoft Fabric, Databricks |
| Data Storage | Lakehouse, Delta Lake |
| Machine Learning | Scikit-learn |
| Visualisation | Power BI |
| Version Control | Git, GitHub |

## Project Architecture

The project will follow a Medallion Lakehouse architecture:

- **Bronze Layer:** Ingest and store raw customer data.
- **Silver Layer:** Clean, transform and validate customer data.
- **Gold Layer:** Create analytics-ready datasets for reporting and machine learning.

## Machine Learning Approach

The project will explore classification algorithms, including:

- Logistic Regression
- Random Forest
- Additional models where appropriate

Model performance will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

## Dataset

The project will initially use the IBM Telco Customer Churn dataset, containing customer demographics, subscription information, service usage and churn labels.

Dataset source: [IBM Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Project Status

**Status: In Progress**

The project is being developed incrementally alongside practical training in Microsoft Fabric, Databricks and NVIDIA AI technologies.

## Planned Deliverables

- End-to-end data engineering pipeline
- Medallion Lakehouse implementation
- Exploratory data analysis
- Customer churn prediction model
- Model evaluation and interpretation
- Interactive Power BI dashboard
- Business insights and recommendations

## Author

Samreen Ajith

Aspiring Data Scientist | AI & Machine Learning | Data Engineering
