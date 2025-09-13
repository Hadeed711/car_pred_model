# 🚗 Car Price Prediction

## 📌 Project Description
The price of a car depends on many factors like brand, features, horsepower, mileage, and more.  
This project aims to build a **machine learning model** that can predict the **selling price of a car** based on these features.  

The dataset used is in **Indian Rupees (Lakhs)**, originally from CarDekho.  
Predicted prices can also be converted into **PKR** for local understanding.

---

## 📊 Dataset
- Features include:
  - `Present_Price`: Current ex-showroom price of the car (in Lakhs INR)
  - `Driven_kms`: Kilometers driven
  - `Owner`: Number of previous owners
  - `Year` (or `Car_Age`): Manufacturing year (used to calculate age of the car)
  - `Fuel_Type`: Petrol / Diesel / CNG
  - `Selling_type`: Dealer or Individual
  - `Transmission`: Manual / Automatic  
- Target:
  - `Selling_Price` (in Lakhs INR)

---

## 🛠️ Steps Covered
1. **Data Loading & Exploration**  
   - Understand dataset structure, missing values, and distributions.  

2. **Data Preprocessing**  
   - Handle categorical variables (One-Hot Encoding).  
   - Create `Car_Age` feature from `Year`.  
   - Drop unnecessary columns.  

3. **Exploratory Data Analysis (EDA)**  
   - Visualize distributions and correlations.  

4. **Model Building**  
   - Linear Regression  
   - Random Forest Regressor  

5. **Model Evaluation**  
   - Metrics: MAE, RMSE, R²  

6. **Prediction on New Data**  
   - Predict selling price for new car inputs.  
   - Show results in both **INR (Lakhs)** and **PKR**.  

---

## 📈 Results
- **Linear Regression**: Baseline model.  
- **Random Forest**: Better performance with higher R² and lower error.  

---

## ▶️ How to Run
1. Clone this repository or download the notebook.  
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
