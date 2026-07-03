# Bank Customer Churn Prediction

A supervised machine learning project that predicts customer churn in the banking sector using demographic and behavioral customer information. The project compares multiple classification algorithms and evaluates their performance using cross-validation and hyperparameter optimization.

---

## Overview

Customer churn prediction enables banks to identify customers likely to leave and take preventive actions to improve customer retention.

This project implements a complete machine learning pipeline including data preprocessing, feature engineering, model training, hyperparameter tuning, and performance evaluation.

---

## Dataset

**Target Variable**

- Exited = 0 → Customer Retained
- Exited = 1 → Customer Churned

The dataset contains customer demographic, financial, and banking-related features.

---

## Methodology

### Data Preprocessing

- Missing value imputation
- Label encoding
- Feature scaling
- SMOTE for class balancing

### Models

- Random Forest
- K-Nearest Neighbors (KNN)
- Decision Tree

### Model Optimization

- K-Fold Cross Validation
- Grid Search Hyperparameter Tuning

### Evaluation Metrics

- Accuracy
- ROC-AUC
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Results

- Best Accuracy: **86%**
- Improved model generalization using SMOTE and hyperparameter optimization.
- Comparative evaluation performed across all implemented classifiers.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- imbalanced-learn (SMOTE)

---

## Repository Structure

```
Bank-Customer-Churn-Prediction/
│
├── churn.csv
├── customer_churn_prediction.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/sarthakag24/Bank-Customer-Churn-Prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch the notebook:

```bash
jupyter notebook customer_churn_prediction.ipynb
```

---

## Future Work

- XGBoost and LightGBM implementation
- Explainable AI using SHAP
- Streamlit deployment
- Deep learning-based churn prediction

---

## Author

**Sarthak Agrawal**

B.Tech, Aerospace Engineering  
Indian Institute of Technology Kanpur

GitHub: https://github.com/sarthakag24
