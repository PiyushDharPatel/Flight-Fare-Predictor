# ✈️ Flight Fare Prediction

![Title Screen](./flight.png)

## 🎯 Project Goal
Predict flight fares for various airlines across different routes using machine learning.

---

## 🔍 What I Did
- Loaded and explored datasets with **pandas**. 
- Cleaned the data: handled **null values**, converted date/time columns, and extracted **day, month, year, hours, and minutes**. 
- Processed the **Duration** column into numerical hours and minutes. 
- Separated **numerical** and **categorical** data for better processing. 
- Handled **outliers** to improve model performance. 
- Encoded categorical data: 
  - One-Hot Encoding for **Destination** 
  - Label Encoding for **Route** after splitting on '→' 
- Mapped key values using **dictionaries** and concatenated processed columns to form the **training dataframe**. 
- Split data into training and testing sets with **Train/Test Split**. 
- Ranked feature importance relative to the dependent feature. 
- Trained multiple models and evaluated using **R², MAE, MSE, RMSE**. 
- Tuned hyperparameters to boost model performance. 
- Saved the best model for future predictions with **pickle**.

---

## 🧠 Models Used

| Model | Description |
|-------|-------------|
| **Linear Regression** | Predicts target values based on independent features; useful for finding relationships and forecasting. |
| **Decision Tree** | Makes decisions by splitting data into a tree-like structure. |
| **KNN (K-Nearest Neighbors)** | Classifies data based on similarity to existing points. |
| **Random Forest** | Ensemble learning using multiple trees (bagging) to improve accuracy. |
| **RandomizedSearchCV** | Optimizes hyperparameters to maximize model performance. |

---

## 📊 Model Comparison

| Model | Accuracy |
|-------|----------|
| Random Forest Regressor | 86% |
| Linear Regression | 63% |
| KNN Regressor | 68% |
| Decision Tree Regressor | 69% |

✅ **Hyperparameter tuning improved Random Forest accuracy to 84%** — the top-performing model!

---

## 🛠 Libraries Needed
- `numpy` 
- `pandas` 
- `matplotlib` 
- `seaborn` 
- `scikit-learn` 
- `datetime` 
- `pickle` 

---

## 🎯 Conclusion
This project demonstrates **end-to-end flight fare prediction**: from data cleaning, feature engineering, and exploratory analysis to model training, evaluation, and optimization. Among all models, the **hyper-tuned Random Forest Regressor** proved to be the most accurate with **84% accuracy**. 

With this model, predicting flight fares becomes **fast, reliable, and highly accurate**.

