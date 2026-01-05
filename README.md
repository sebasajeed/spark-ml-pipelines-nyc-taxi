# Scalable ML Pipelines with Apache Spark (NYC Taxi Data)

This repository demonstrates an end-to-end big data analytics and machine learning
workflow built using Apache Spark (PySpark) on Databricks.

The project focuses on scalable data processing, predictive modeling, and
evaluation using real-world transportation data.

## Tech Stack
- Apache Spark (PySpark)
- Databricks
- Spark SQL
- Spark MLlib
- Python

## Dataset
NYC Taxi & Limousine Commission (TLC) – Yellow Taxi Trip Data (January 2015)

The dataset contains millions of trip records including:
- Fare and total amounts
- Trip distance and duration
- Passenger count
- Pickup and drop-off timestamps
- Geographic coordinates

Raw data files are not included due to size and licensing constraints.

## Notebook Overview
The notebook contains the complete workflow:
- Data ingestion and schema inspection
- Data cleaning and validation
- Feature engineering (time-based, distance-based, trip duration)
- Exploratory data analysis (EDA)
- Classification pipelines (Decision Tree, Logistic Regression)
- Regression pipelines (Linear Regression, Random Forest)
- Hyperparameter tuning and model evaluation
- Model persistence (saving and loading Spark ML pipelines)

## Key Results
- Decision Tree classifier achieved ~0.98 F1 score for high-fare trip prediction.
- Random Forest regressor achieved ~0.80 R² with consistent performance across samples.
- Non-linear models outperformed linear models on large-scale, real-world data.

## Model Lifecycle & Reproducibility
All models were built using Spark ML Pipelines, enabling consistent preprocessing,
cross-validated training, and reproducible inference via saved and loaded models.

## Relevance to Enterprise Analytics
This project reflects production-style analytics workflows commonly used in
large-scale financial and data platforms:
- Scalable data processing
- Predictive modeling
- Performance evaluation
- Reproducible engineering practices
