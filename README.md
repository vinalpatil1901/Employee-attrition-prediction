# Employee Attrition Prediction

## Project Overview

Employee attrition is a major challenge for organizations because losing employees increases hiring costs, training expenses, and reduces productivity. This project uses Machine Learning to predict whether an employee is likely to leave the company based on factors such as job satisfaction, income, overtime, work-life balance, and years at the company.

The goal is to help HR teams identify at-risk employees and take proactive steps to improve employee retention.

---

## Dataset

Dataset: IBM HR Analytics Employee Attrition Dataset

- Total Records: 1470 Employees
- Target Variable: Attrition (Yes/No)

---

## Objectives

- Explore and understand employee attrition patterns
- Clean and preprocess HR data
- Perform Exploratory Data Analysis (EDA)
- Train and compare multiple classification models
- Identify the most important factors influencing employee attrition
- Provide business recommendations for HR teams

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Machine Learning Models

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

---

## Model Performance

| Model | Precision | Recall | F1 Score | ROC-AUC |
|---------|---------|---------|---------|---------|
| Logistic Regression | 0.345 | 0.617 | 0.443 | 0.798 |
| Random Forest | 0.500 | 0.085 | 0.145 | 0.769 |
| Gradient Boosting | 0.588 | 0.213 | 0.313 | 0.794 |

Logistic Regression achieved the best overall performance for identifying employees who are likely to leave the company.

---

## Visualizations

- Attrition by Department and Job Role
- Monthly Income vs Attrition
- Confusion Matrix Heatmap
- Top 10 Feature Importance
- ROC Curve Comparison

---

## Business Insights

- Job satisfaction and work-life balance play an important role in employee retention.
- Employees with lower income levels tend to have higher attrition rates.
- Overtime can increase the likelihood of employees leaving.
- Years at the company can influence attrition behavior.

---

## Project Structure

```
employee-attrition-prediction/
│
├── analysis.ipynb
├── HR_Attrition.csv
├── Employee_Attrition_Summary.pdf
├── charts/
│   ├── chart1.png
│   ├── chart2.png
│   ├── chart3.png
│   ├── chart4.png
│   └── chart5.png
└── README.md
```

---

## Author

Vinal Patil
