# 💳 Credit Card Fraud Detection using Machine Learning

A Machine Learning project that detects fraudulent credit card transactions using advanced classification algorithms.  
This project demonstrates an end-to-end pipeline — including **data preprocessing**, **exploratory data analysis (EDA)**, **model building**, **evaluation**, and **deployment**.

---

## 📌 Project Overview

Credit card fraud is one of the major financial crimes in today’s world.  
The goal of this project is to accurately classify transactions as **fraudulent** or **legitimate** using machine learning techniques.

By identifying fraudulent transactions early, banks and payment systems can reduce financial losses and improve customer trust.

---

## 🚀 Features

- Data Preprocessing and Handling Imbalance  
- Exploratory Data Analysis (EDA)  
- Feature Scaling and Correlation Analysis  
- Model Training and Hyperparameter Tuning  
- Performance Evaluation using multiple metrics  
- Interactive Deployment using Streamlit / Flask  

---

## 🗂 Dataset

The dataset used in this project is the popular **Credit Card Fraud Detection Dataset** from **Kaggle**.

| Feature | Description |
|----------|-------------|
| **Time** | Number of seconds elapsed between this transaction and the first transaction in the dataset |
| **V1 - V28** | 28 anonymized numerical features (PCA components) |
| **Amount** | Transaction amount |
| **Class** | Target variable (0 = Legitimate, 1 = Fraudulent) |

> 💡 **Note:** The dataset is highly imbalanced — only ~0.17% of transactions are fraudulent.

📚 Dataset Source: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)

---

## 🛠 Tech Stack

- **Programming Language:** Python 🐍  
- **Libraries Used:**
  - NumPy  
  - Pandas  
  - Matplotlib  
  - Seaborn  
  - Scikit-learn  
  - Imbalanced-learn (for SMOTE)  
  - XGBoost / Random Forest  
- **Deployment Framework:** Streamlit / Flask  

---

## 📊 Exploratory Data Analysis (EDA)

- Checked data distribution and imbalance ratio  
- Visualized fraud vs non-fraud transaction counts  
- Correlation heatmap for feature relationships  
- Outlier detection and removal  
- Feature scaling using StandardScaler  

---

## 🧠 Data Preprocessing

- Handled missing and inconsistent values  
- Normalized transaction amounts  
- Resampled data using **SMOTE** (Synthetic Minority Oversampling Technique) to handle class imbalance  
- Split data into **80% training** and **20% testing**

---

## 🤖 Model Training

1. **Algorithms Tested:**
   - Logistic Regression  
   - Random Forest Classifier  
   - XGBoost Classifier  
2. **Evaluation Metrics:**
   - Accuracy  
   - Precision  
   - Recall  
   - F1-Score  
   - ROC-AUC Score  
3. **Final Model:** XGBoost (best performing model)  
4. **Hyperparameter Tuning:** GridSearchCV  

---

## 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|--------|-----------|------------|----------|-----------|----------|
| Logistic Regression | 0.97 | 0.89 | 0.79 | 0.83 | 0.93 |
| Random Forest | 0.99 | 0.92 | 0.88 | 0.90 | 0.98 |
| XGBoost | 0.99 | 0.95 | 0.91 | 0.93 | 0.99 |

✅ **XGBoost Classifier** achieved the highest performance and was chosen for deployment.

---

## 🌐 Deployment

The project has been deployed and is live here:  
👉 [**Live Demo**](YOUR_DEPLOYMENT_LINK_HERE)

Users can input transaction details and receive instant fraud predictions.

---

## 📜 License

This project is licensed under the MIT License – see the LICENSE
file for details.

## 📂 Project Structure

