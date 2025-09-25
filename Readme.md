# 🎬 Netflix Customer Churn Prediction

## 🌟 Project Overview

This project is a comprehensive analysis and machine learning approach to predict customer churn in a subscription-based service, using a dataset simulating a *Netflix Userbase*. The goal is to understand the factors driving customer attrition and build a robust classification model to identify users at risk of churning.

---

## 🎯 Project Goal

* Perform *Exploratory Data Analysis (EDA)* to uncover patterns and relationships within the user data.
* Clean and preprocess the dataset, including handling categorical features and feature scaling.
* Develop, train, and evaluate multiple *Machine Learning classification models* to predict customer churn.
* Determine the *best-performing model* for deployment based on metrics like accuracy, precision, and recall.

---

## 💾 Dataset

The core of this project relies on the following dataset:

* **Netflix Userbase.csv**: Contains features such as Subscription Type, Monthly Revenue, Country, Age, Gender, Device, and *Churn Status* (derived during the analysis, likely based on payment dates or a similar feature).

---

## 💻 Methodology and Models

The analysis is documented across the various Jupyter Notebooks (B1.ipynb, B2_Final_Notebook (1).ipynb, Netflix_customer_churn__prediction*.ipynb).

### Analysis Steps:
1.  *Data Preprocessing: Calculating key features like **Tenure*, converting date columns, and encoding categorical variables.
2.  *Feature Engineering*: Preparing features for model consumption, including standardization/scaling.
3.  *Model Comparison*: Several classification algorithms were tested for predictive accuracy:
    * *Logistic Regression*
    * *K-Nearest Neighbors (KNN)*
    * *Decision Tree Classifier*
    * *Random Forest Classifier*
    * *XGBoost Classifier*

---

## ✨ Key Findings

The machine learning phase demonstrated significant predictive power. The models showed strong results in identifying potential churners, with ensemble methods generally outperforming simpler models.

| Model | Reported Accuracy (Example) |
| :--- | :--- |
| Random Forest Classifier | ~94.62% |
| XGBoost Classifier | ~94.50% |
| Decision Tree Classifier | ~86.50% |

*Conclusion: The **Random Forest Classifier* (or similar ensemble model like XGBoost) proved to be the most effective model for this churn prediction task.

---

## 📁 Project Structure