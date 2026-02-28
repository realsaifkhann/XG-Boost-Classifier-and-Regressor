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

# ⚙️ Working of XGBoost (Classification & Regression)

---

## 🔄 Step-by-Step Working

### 1️⃣ Create a Base Model

* **Classification:** Start with initial log-odds value.
* **Regression:** Start with mean of the target variable.

---

### 2️⃣ Generate Predictions

Use the current model to predict outputs for all samples.

---

### 3️⃣ Calculate Residuals (Loss)

Compute prediction error:

* **Classification:** Log Loss
* **Regression:** MSE / MAE

Residuals represent how much the model is wrong.

---

### 4️⃣ Build a Binary Decision Tree

Train a small tree to predict residuals (not the original target).

The tree focuses on correcting previous mistakes.

---

### 5️⃣ Compute Similarity Weight

For each leaf node:

* Calculate using gradients & second-order gradients (Hessians).
* Determines how much to adjust predictions.

---

### 6️⃣ Calculate Information Gain

For each split:

* Compute gain (reduction in loss).
* Choose the split with maximum gain.

---

### 🔁 Repeat

Add the tree to the model → Update predictions → Recalculate residuals → Build next tree.

This continues for multiple boosting rounds.

---

# 🎯 Core Difference

| Task           | Loss Function | Output              |
| -------------- | ------------- | ------------------- |
| Classification | Log Loss      | Probability / Class |
| Regression     | MSE / MAE     | Numeric Value       |

---

### 📌 Final Insight

XGBoost improves performance by:

* Minimizing loss sequentially
* Using gradient + second-order optimization
* Selecting splits based on maximum information gain
* Applying regularization to prevent overfitting

---

### 🎯 Quick Summary

XGBoost is a boosting algorithm that improves predictions by building trees sequentially.
The classifier handles categorical outputs, while the regressor handles continuous outputs — the main difference lies in the loss function and output type.
