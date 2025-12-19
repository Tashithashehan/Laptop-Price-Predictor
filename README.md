
# 💻 Laptop Price Predictor

A Machine Learning project that estimates the price of a laptop based on its hardware specifications  
(RAM, CPU, GPU, Storage, etc.).

This project includes a complete ML pipeline — from data preprocessing 

---

## 📖 Project Overview

The goal of this project is to provide users with an accurate price estimate for laptops.

Since the laptop market has a high variance in pricing, this model helps identify whether a laptop is priced fairly based on its components.

---

## 🔑 Key Steps Taken

### 🧹 Data Cleaning
- Handled missing values  
- Standardized feature names  

### 🧠 Feature Engineering
- Created a **PPI (Pixels Per Inch)** feature from screen resolution  
- Simplified CPU and GPU brands into categories  
- Split storage into **HDD** and **SSD** columns  

### ⚙️ Preprocessing
- Applied **Log Transformation** to the target variable (Price) to handle skewness  
- Used **One-Hot Encoding** for categorical features  
- Used **StandardScaler** to normalize numerical features  

### 📊 Modeling
- Compared:
  - Linear Regression  
  - Decision Tree  
  - Random Forest  

---

## 📈 Model Performance

After evaluating multiple algorithms, the **Random Forest Regressor** was selected as the best-performing model.

| Model               | R² Score (Accuracy) | MAE (Log Scale) |
|--------------------|---------------------|----------------|
| Random Forest       | 84.1%               | 0.178          |
| Linear Regression   | 78.3%               | 0.221          |
| Decision Tree       | 76.0%               | 0.215          |

---

## 🛠️ Technologies Used

- **Python**
  - Pandas  
  - NumPy  
  - Scikit-learn  
- **Matplotlib & Seaborn** (Data Visualization)  


---
## 📁 Dataset

The dataset used for this project is available on **Kaggle**:

🔗 **Laptop Price Prediction Cleaned Dataset** –  
https://www.kaggle.com/datasets/gyanprakashkushwaha/laptop-price-prediction-cleaned-dataset


## 📌 Author

Developed by **Tashitha Shehan**  
📧 Contact: tashithashehan@gmail.com

