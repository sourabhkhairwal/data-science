# Week 3 — EDA & Machine Learning Introduction

**Topics:** Outlier Detection, Correlation, Feature Selection ·
Linear Regression (Scikit-Learn)

## Contents

### 1. [Practice Questions](01_practice_questions.ipynb)
1. Check dataset shape, columns, nulls.
2. Detect outliers using IQR.
3. Drop unimportant columns.
4. Find correlation between target and features.

### 2. [Week 3 Project — Predict Student Performance](02_week_3_student_performance_regression.ipynb)
- **Objective:** Learn a regression model (Scikit-Learn).
- **Dataset:** [Student Performance (Multiple Linear Regression) — Kaggle](https://www.kaggle.com/datasets/nikhil7280/student-performance-multiple-linear-regression),
  included here as `Student_Performance.csv` (10,000 students; Kaggle
  describes it as synthetic). Columns: Hours Studied, Previous Scores,
  Extracurricular Activities, Sleep Hours, Sample Question Papers
  Practiced, Performance Index (target).
- **Tasks:** Split data into train-test · Apply Linear Regression ·
  Predict Performance Index · Evaluate accuracy (R² and MAE).

## Key results

- Dataset: 10,000 rows, 6 columns, 0 nulls, **0 IQR outliers** in any
  numeric column.
- Correlation with Performance Index: Previous Scores **0.915**, Hours
  Studied 0.374, Sleep Hours 0.048, Sample Papers Practiced 0.043,
  Extracurricular Activities 0.025.
- Linear Regression (80/20 split, random_state=42): **R² = 0.989,
  MAE = 1.61 points, RMSE = 2.02 points** on the test set.
- Coefficients: Hours Studied +2.85 points/hour, Previous Scores
  +1.02 points/mark — the two features that drive the prediction.
- Example: a new student (7 study hours, previous score 85,
  extracurricular Yes, 7 sleep hours, 5 sample papers) is predicted at
  Performance Index **77.40**.

Both notebooks are already executed, so the answers are visible directly
on GitHub without running anything.
