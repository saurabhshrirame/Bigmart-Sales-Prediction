# 🛒 Big Mart Sales Prediction  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)  
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green)  
![License](https://img.shields.io/badge/License-MIT-orange)  

> Predict sales of products at Big Mart outlets using machine learning for better inventory management and business decisions.

---

## 📌 Overview  
This project predicts the sales of products at **Big Mart stores** using **regression models**.  
The predictions are based on product attributes, store details, and historical sales data.  

Accurate sales forecasting helps in:
- 📦 Inventory optimization  
- 💰 Pricing strategy  
- 🏬 Store performance analysis  

---

## 📂 Dataset  

The dataset contains information on products sold across various Big Mart outlets.  

| Column | Description |
|--------|-------------|
| `Item_Identifier` | Unique product ID |
| `Item_Weight` | Weight of the product |
| `Item_Fat_Content` | Low Fat / Regular |
| `Item_Visibility` | % of display area allocated |
| `Item_Type` | Product category |
| `Item_MRP` | Maximum Retail Price |
| `Outlet_Identifier` | Unique store ID |
| `Outlet_Establishment_Year` | Year of store opening |
| `Outlet_Size` | Store size (Small/Medium/High) |
| `Outlet_Location_Type` | Tier of city |
| `Outlet_Type` | Grocery / Supermarket type |
| `Item_Outlet_Sales` | Sales of product at a store (Target) |

📊 **Rows:** ~8,523 | **Columns:** 12  

---

## 🛠️ Technologies Used  

- **Python** 🐍  
- **Pandas, NumPy** – Data manipulation  
- **Matplotlib, Seaborn** – Visualization  
- **Scikit-learn** – Machine learning models  
- **Jupyter Notebook** – Development environment  

---

## 📊 Workflow  

1. **Data Loading & Cleaning**
   - Handle missing values  
   - Fix categorical inconsistencies  
2. **Feature Engineering**
   - Encode categorical variables  
   - Create new features (e.g., store age)  
3. **EDA**
   - Visualize trends and correlations  
4. **Model Training**
   - Linear Regression  
   - Decision Tree Regressor  
   - Random Forest Regressor  
   - XGBoost Regressor  
5. **Model Evaluation**
   - Metrics: RMSE, R² Score  
6. **Prediction**
   - Generate predictions for unseen data  

---

## 📈 Results  

| Model | R² Score | RMSE |
|-------|----------|------|
| Linear Regression | 0.56 | 1,130 |
| Decision Tree | 0.68 | 980 |
| Random Forest | 0.72 | 910 |
| XGBoost | **0.75** | **860** |

> **Best Model:** XGBoost with highest accuracy and lowest RMSE.  

---

