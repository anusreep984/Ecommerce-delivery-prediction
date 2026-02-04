# Ecommerce Delivery Prediction

This project predicts *delivery_days* for ecommerce orders using a *Linear Regression* model. It demonstrates a complete machine learning workflow including data preprocessing, feature engineering, modeling, and evaluation.

---

## Project Objective

- Predict the number of days required to deliver an order  
- Analyze key factors affecting delivery time  
- Build a clean and reusable ML pipeline  

---

## Dataset Summary

The dataset contains over *35,000 ecommerce orders* with features related to products, location, logistics, and external factors.

*Key Columns:*
- product_category  
- city  
- distance_km  
- shipping_mode  
- product_weight_kg  
- price  
- festival_season  
- weather_delay  
- order_date  
- delivery_days (target)

---

## Target Variable

*delivery_days* – Number of days taken to deliver an order (Regression target)

---

## Machine Learning Approach

### 1. Data Preprocessing
- Handle missing values  
- Convert date features to weekday  
- Drop unnecessary ID columns  

### 2. Feature Engineering
- Numerical features scaled using *StandardScaler*  
- Categorical features encoded using *OneHotEncoder*  

### 3. Model
- Linear Regression  
- Implemented using *Scikit-learn Pipeline*  

### 4. Train-Test Split
- 80% training data  
- 20% testing data  

---

## Model Evaluation

The model performance is evaluated using:
- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

---

## Prediction Output

- Predicts delivery_days for new orders  
- Arrival date can be calculated as:
- Predictions
Predict delivery_days
Predict arrival_date = order_date + predicted_days

# Author

ANUSREE P
