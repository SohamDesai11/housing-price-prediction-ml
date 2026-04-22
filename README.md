# Housing Price Prediction using Machine Learning

## Project Overview

This project predicts Canadian residential housing prices using Machine Learning techniques using a Jupyter Notebook (`.ipynb`) workflow.

The problem is formulated as a supervised regression task where the goal is to estimate residential property sale prices based on structured property and socioeconomic features.

---

## Features Used

The model uses the following input features:

- Number_Beds
- Number_Baths
- Population
- Latitude
- Longitude
- Median_Family_Income

### Target Variable

- Price (Housing Sale Price in CAD)

---

## Models Implemented

### Baseline Models

- Linear Regression
- K-Nearest Neighbors (KNN)

### Advanced Models

- Random Forest Regressor
- XGBoost Regressor

### Final Selected Model

- Tuned XGBoost Regressor

This model achieved the best performance and was selected for final deployment.

---

## Final Results

| Model | RMSE ($) | MAE ($) | R² |
|---|---:|---:|---:|
| Linear Regression | 861,110.58 | 413,836.79 | 0.282 |
| KNN Regressor | 790,276.43 | 344,349.86 | 0.395 |
| Random Forest | 766,567.37 | 315,019.65 | 0.431 |
| XGBoost Default | 761,407.92 | 311,141.82 | 0.438 |
| XGBoost Tuned | **742,678.66** | **310,174.83** | **0.466** |

---

## Dataset

Dataset Source:

Canadian House Prices for Top Cities

Kaggle Link:

https://www.kaggle.com/datasets/jeremylarcher/canadian-house-prices-for-top-cities

The dataset contains:

- 35,768 residential property records
- Canadian housing listings
- Geographic information
- Income and population data

---
