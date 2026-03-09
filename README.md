# Blood Donation Prediction Using Machine Learning

## Project Overview

This project builds a machine learning model to predict whether a person will donate blood in the future based on historical donation data.

Blood banks often face shortages of blood supply. Predicting potential donors can help hospitals and blood banks manage resources efficiently.

---

## Dataset

The dataset contains information about blood donors.

Features include:

* Recency (months since last donation)
* Frequency (total number of donations)
* Monetary (total blood donated in c.c.)
* Time (months since first donation)

Target Variable:

* Whether the person donated blood in March 2007.

---

## Project Workflow

### 1 Data Preprocessing

* Handle missing values
* Feature selection
* Train-test split

### 2 Exploratory Data Analysis

* Distribution analysis
* Correlation heatmap
* Feature importance

### 3 Machine Learning Models

The following models were used:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine

---

## Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Random Forest performed the best among the tested models.

---

## Tools and Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## Project Structure

blood-donation-prediction-ml

│

├── BloodDonationPredictionMain.ipynb

├── transfusion.csv

├── README.md

---

## Future Improvements

* Hyperparameter tuning
* Deep learning models
* Deployment using Flask or Streamlit

---

## Author

Yussouf R
Junior Data Scientist
