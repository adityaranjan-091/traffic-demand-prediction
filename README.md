# 🚦 Traffic Demand Prediction

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange.svg)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-yellow.svg)

This project provides a complete machine learning pipeline to predict traffic demand based on spatial (geohash) and temporal features. It systematically evaluates multiple regression models to identify the most accurate predictor for urban traffic flows.

## 📋 Project Overview

The prediction pipeline consists of the following key stages:
* **Data Loading & Cleaning:** Handling missing values in temperature, weather conditions, and road types.
* **Feature Engineering:** Label encoding categorical variables and normalizing numerical features for optimal model performance.
* **Model Comparison:** Benchmarking several state-of-the-art algorithms:
    * Random Forest Regressor
    * HistGradientBoosting Regressor
    * XGBoost
    * LightGBM
    * CatBoost
* **Prediction:** Generating final demand forecasts on the unseen test set.

## 📁 Repository Structure

```text
traffic-demand-prediction/
├── data/
│   ├── raw/                  # train.csv and test.csv here
│   └── output/               # predictions.csv here
├── notebooks/
│   └── traffic_demand_prediction.ipynb
└── README.md
```

## ⚙️ Requirements

To run the code, ensure you have the required libraries installed. You can install them via pip:

```bash
pip install numpy pandas scikit-learn xgboost lightgbm catboost
```

## 🚀 Usage

1. Ensure your dataset files (`train.csv` and `test.csv`) are safely placed in the `data/raw/` directory.
2. Open the Jupyter Notebook located in `notebooks/traffic_demand_prediction.ipynb`.
3. Run the cells sequentially to train the models and evaluate their performance.
4. The final predictions will be automatically exported to `data/output/predictions.csv`.

## 📊 Results

Extensive benchmarking revealed that the **Random Forest Regressor** currently yields the highest predictive accuracy, achieving an **R² score of ~0.93**.