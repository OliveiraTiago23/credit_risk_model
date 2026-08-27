# credit_risk_model
End-to-end credit risk analysis and machine learning project. Includes data cleaning, exploratory data analysis, outlier detection, visualization, risk analysis, and comparison of Decision Tree, Extra Trees, Random Forest, and XGBoost models, with a prediction app.
# Credit Risk Analysis & Prediction

## 📌 Overview

This project presents an end-to-end **data analysis and machine learning workflow** focused on credit risk prediction.

The objective is to explore and understand the dataset, identify the factors associated with credit risk, and compare several machine learning models to determine the most accurate approach for risk prediction.

The project also includes a prediction application using the trained and serialized models.

---

## 🔎 Project Workflow

### 1. Data Collection & Preprocessing

* Downloading and loading the dataset
* Cleaning and preprocessing the data
* Handling duplicate records
* Checking data quality and consistency
* Preparing the dataset for exploratory analysis and machine learning

### 2. Exploratory Data Analysis

The dataset is explored through various statistical and visual approaches.

**Quantitative variables:**

* Histograms to analyze distributions
* Detection and investigation of potential outliers
* Statistical exploration of numerical features

**Qualitative variables:**

* `sns.countplot` to visualize categorical distributions
* Analysis of relationships between categorical variables
* Correlation matrix to identify relationships between numerical features

### 3. Credit Risk Analysis

The project then focuses specifically on the relationship between the different features and **credit risk**.

Several visualizations are used to investigate these relationships, including:

* Boxplots
* `sns.countplot`
* Distribution analysis
* Correlation analysis

This step helps identify which variables may have the strongest relationship with the target risk category.

---

## 🤖 Machine Learning

Several classification algorithms are trained and evaluated:

* 🌳 **Decision Tree**
* 🌲 **Extra Trees**
* 🌳 **Random Forest**
* 🚀 **XGBoost**

The models are compared based on their predictive performance in order to identify the most accurate model for credit risk prediction.

---

## 🚀 Prediction Application

The project also includes an application allowing predictions to be made using the trained machine learning models.

The models and preprocessing components are serialized using:

* `joblib`
* `.pkl` files

This makes it possible to reuse the trained models without retraining them every time the application is launched.

---

## 🛠️ Technologies

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **XGBoost**
* **Joblib**
* **Pickle**

---

## 📂 Project Structure

```text
.
├── data/
│   └── dataset
├── notebooks/
│   └── analysis.ipynb
├── models/
│   ├── model.pkl
│   └── preprocessing.pkl
├── app/
│   └── application files
├── requirements.txt
└── README.md
```

---

## 🎯 Objectives

The main objectives of this project are to:

1. Clean and prepare a real-world dataset.
2. Perform an exploratory data analysis.
3. Identify potential outliers and important relationships.
4. Analyze the factors associated with credit risk.
5. Train and compare multiple machine learning algorithms.
6. Select the best-performing model.
7. Integrate the trained model into a prediction application.

---

## 📊 Results

The different machine learning models are compared to determine which approach provides the best predictive performance for the credit risk classification task.

The final selected model is then integrated into the application for making predictions on new observations.

---

## 👤 Author

**[Your Name]**

Feel free to explore the project and its different components.
