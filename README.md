# 🚀 XGBoost: Classifier & Regressor

## 📌 Overview

XGBoost is an advanced boosting algorithm that builds decision trees sequentially.
Each new tree corrects the errors made by previous trees using gradient-based optimization.

It is widely used for both **classification** and **regression** problems due to its high performance and built-in regularization.

---

## 📊 XGBoost Classifier

### 🔹 Used For

Categorical target variables (e.g., fraud detection, churn prediction).

### 🔹 Key Points

* Uses classification loss (commonly Log Loss)
* Outputs probability and final class label
* Evaluated using Accuracy, F1-score, ROC-AUC

### 🔹 Goal

Minimize classification error by correcting previous mistakes step-by-step.

---

## 📈 XGBoost Regressor

### 🔹 Used For

Continuous numerical targets (e.g., price prediction, sales forecasting).

### 🔹 Key Points

* Uses regression loss (MSE / MAE)
* Outputs continuous numeric values
* Evaluated using RMSE, MAE, R²

### 🔹 Goal

Minimize numerical prediction error by learning residual patterns sequentially.

---

## 🔎 Classifier vs Regressor

| Feature       | Classifier  | Regressor     |
| ------------- | ----------- | ------------- |
| Target        | Categorical | Continuous    |
| Loss Function | Log Loss    | MSE / MAE     |
| Output        | Class Label | Numeric Value |

---

## ⭐ Why XGBoost?

* High predictive accuracy
* Regularization reduces overfitting
* Handles missing values
* Efficient and scalable

---

### 🎯 Quick Summary

XGBoost is a boosting algorithm that improves predictions by building trees sequentially.
The classifier handles categorical outputs, while the regressor handles continuous outputs — the main difference lies in the loss function and output type.
