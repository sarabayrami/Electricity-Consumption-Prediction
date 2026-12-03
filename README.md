# Electricity Consumption Prediction ⚡

## Overview
This project focuses on analyzing electricity consumption data and predicting consumption patterns using Machine Learning regression algorithms.

The workflow includes data exploration, visualization, outlier detection, feature engineering, model training, and performance evaluation.

## Dataset
- 2,000 observations
- 2 features: `time` and `consumption`
- No missing values detected

## Project Workflow

### 1. Data Exploration
- Loading the dataset using Pandas
- Inspecting data structure and statistical summaries
- Checking for missing values
- Visualizing raw electricity consumption data

### 2. Data Cleaning
- Detecting outliers using the Z-score method
- Removing observations with an absolute Z-score greater than or equal to 1.8
- Removing 34 outliers
- Comparing data distributions before and after cleaning

### 3. Feature Engineering
Creating additional time-based features:
- Normalized time
- Sine transformation
- Cosine transformation
- Squared normalized time

### 4. Model Training
Five regression models were implemented and compared:

- Linear Regression
- Ridge Regression (L2)
- Lasso Regression (L1)
- Random Forest Regressor
- Gradient Boosting Regressor

The dataset was split into training and testing sets (80/20), and StandardScaler was used for feature scaling.

### 5. Model Evaluation
Models were evaluated using:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Results

| Model | R² Score |
|---|---:|
| Ridge Regression | 0.9561 |
| Linear Regression | 0.9561 |
| Gradient Boosting | 0.9503 |
| Lasso Regression | 0.9445 |
| Random Forest | 0.9417 |

## Best Performing Model
Ridge Regression achieved the highest R² score of approximately **0.9561**, indicating a strong fit on the test dataset.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn

## Key Skills Demonstrated
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Outlier Detection
- Feature Engineering
- Regression Modeling
- Model Comparison and Evaluation
  ##Author: Sara Bayrami**
---

*This project was developed as part of my Machine Learning and Data Science learning journey.*
