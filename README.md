# 📘 Assignment 8 — Ensemble Methods for Regression  
### **Bike Sharing Demand Prediction using Bagging, Boosting, and Stacking**

---

## 📝 Introduction

This project explores and compares different ensemble learning methods for a real-world regression problem using the **Bike Sharing Demand** dataset. The objective is to predict the hourly number of bike rentals (`cnt`) using temporal, seasonal, and weather-related features.

The assignment covers:
- Data preprocessing and feature engineering  
- Baseline models (Linear Regression & Decision Tree)  
- Ensemble methods: Bagging, Gradient Boosting, and Stacking  
- Model evaluation using RMSE  
- Insights on bias–variance trade-offs  

---

# ✅ **Task A.1 — Data Preprocessing**

The dataset was prepared using a clean and structured preprocessing pipeline:

### ✅ Steps Performed
- Loaded the dataset (`hour.csv`) with 17,379 hourly observations.
- Dropped non-predictive or leakage-prone columns:
  - `instant` (index)
  - `dteday` (raw date string)
  - `casual`, `registered` (components of the target)
- Identified feature types:
  - **Numerical:** `temp`, `atemp`, `hum`, `windspeed`
  - **Categorical:** `season`, `yr`, `mnth`, `hr`, `holiday`, `weekday`, `workingday`, `weathersit`
- Applied **One-Hot Encoding** to categorical features.
- Standardized numerical features using **StandardScaler**.
- Used an **80/20 chronological train–test split** to respect time dependency.
- Built a `ColumnTransformer` combining encoding and scaling.

This resulted in a clean, leakage-free dataset suitable for ML modeling.

---

# ✅ **Task A.2 — Baseline Models**

Two baseline regression models were trained:

### ✅ 1. **Linear Regression**
- Captures smooth global trends in hour, season, and weather.
- Works effectively with one-hot encoded categorical features.  
**RMSE:** **133.83**

### ✅ 2. **Decision Tree (max_depth = 6)**
- High bias due to shallow depth.
- Cannot fully capture complex interactions.  
**RMSE:** 158.55

### ✅ Baseline Selection
Since Linear Regression achieved the lower RMSE, **it was chosen as the baseline** for comparison.

---

# ✅ **Task B — Bagging Regression**

A Bagging Regressor was trained with 50 shallow Decision Trees.

### ✅ Key Concept
Bagging reduces **variance** by averaging predictions from multiple independently trained models.

### ✅ Result
- RMSE: **155.44**
- Slightly better than the Decision Tree but worse than the baseline.
- Bagging cannot fix the **high bias** of shallow trees.

### ✅ Interpretation
Bagging helps only when the base model has high variance.  
Here the trees are too shallow → both Bagging and the single tree underfit.

---

# ✅ **Task C — Gradient Boosting Regression**

Gradient Boosting was implemented with 100 estimators.

### ✅ Key Concept
Boosting reduces **bias** by training models sequentially, each one correcting residual errors from the previous model.

### ✅ Result
- RMSE: **123.14**
- Strong improvement over baseline and Bagging.
- Captures nonlinear patterns like:
  - hour × workingday  
  - season × weather  
  - temperature × humidity  

### ✅ Interpretation
Boosting successfully reduces the bias present in the shallow Decision Tree and produces a much stronger model.

---

# ✅ **Task D — Stacking Ensemble**

A Stacking Regressor combined:
- **KNN Regressor**
- **Bagging Regressor**
- **Gradient Boosting Regressor**

Using **Ridge Regression** as the meta-learner.

### ✅ Result
- **RMSE:** **112.94**  
- Best performing model overall.

### ✅ Interpretation
Stacking works because:
- KNN captures local patterns  
- Bagging provides stability  
- Gradient Boosting learns global nonlinear trends  
- Ridge combines them optimally  
This creates a model more powerful than any individual learner.

---

# ✅ **Comparative RMSE Table**

| Model                                   | RMSE        |
|-----------------------------------------|-------------|
| **Linear Regression (Baseline)**        | **133.83**  |
| Decision Tree (max_depth = 6)           | 158.55      |
| Bagging (50 × Decision Trees)           | 155.44      |
| Gradient Boosting (100 estimators)      | 123.14      |
| **Stacking (KNN + Bagging + GB + Ridge)** | **112.94 ✅ Best** |

---

# ✅ **Conclusion**

This assignment demonstrates how ensemble learning methods improve predictive performance for regression tasks:

- **Linear Regression** captured the underlying smooth trends well.
- **Decision Tree** and **Bagging** underperformed due to high bias.
- **Gradient Boosting** significantly improved accuracy by reducing bias.
- **Stacking** delivered the best results by combining diverse models with complementary strengths.

### ✅ Final Takeaway  
**Stacking achieved the lowest RMSE (112.94), proving to be the most accurate and robust model for forecasting hourly bike rental demand.**  
This showcases the power of advanced ensemble methods in real-world predictive analytics.

---

# ✅ **End of README**

