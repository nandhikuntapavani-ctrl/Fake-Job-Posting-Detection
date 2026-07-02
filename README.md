# 🕵️ Fake Job Posting Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Project-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange)

---

## 📌 Project Overview

Fake job postings are increasing on online recruitment platforms, causing scams, identity theft, and financial fraud.

This project builds a **Machine Learning classification system** that can automatically detect whether a job posting is:

✅ Legitimate
❌ Fraudulent

By analyzing both **textual** and **structured** job-related data, the model helps identify suspicious listings.

---

## 🎯 Objective

The main objectives of this project are:

* Detect fake job postings using Machine Learning
* Clean and preprocess job data
* Perform exploratory data analysis
* Train classification models
* Evaluate model performance using metrics

---

## 📂 Dataset Information

The dataset contains job-related features such as:

* Job Title
* Location
* Department
* Salary Range
* Company Profile
* Job Description
* Requirements
* Benefits
* Employment Type
* Industry
* Experience Required

### Target Variable

| Value | Meaning          |
| ----- | ---------------- |
| 0     | Real Job Posting |
| 1     | Fake Job Posting |

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Platform:** Google Colab
* **Libraries:**

  * pandas
  * NumPy
  * Matplotlib
  * Seaborn
  * scikit-learn

---

## 🔄 Project Workflow

### 1️⃣ Data Loading

* Import dataset into Colab
* Read CSV file using Pandas
* Understand dataset dimensions

### 2️⃣ Data Preprocessing

* Handle missing values
* Remove duplicates
* Clean text columns
* Encode categorical features

### 3️⃣ Exploratory Data Analysis (EDA)

Analyzed:

* Class imbalance
* Missing values
* Important feature distributions
* Correlations

### 4️⃣ Feature Engineering

* Convert text into machine-readable format
* Label encoding
* Numerical transformation

### 5️⃣ Model Training

Models used:

* Logistic Regression
* Decision Tree
* Random Forest
* Naive Bayes

### 6️⃣ Model Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

---

## 📊 Machine Learning Pipeline

```text
Raw Dataset
   ↓
Data Cleaning
   ↓
EDA
   ↓
Feature Engineering
   ↓
Train-Test Split
   ↓
Model Training
   ↓
Evaluation
   ↓
Prediction
```

---

## 🚀 Results

The trained model successfully predicts whether a job posting is fake or real.

### Key Outcomes

✔ Improved fraud detection
✔ Reduced manual screening effort
✔ Helps protect job seekers from scams



