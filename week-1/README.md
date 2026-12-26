# Week 1 — Python for Data Analysis

**Topics:** NumPy, Pandas, Basic Data Cleaning

## Contents

### 1. [Practice Questions](01_practice_questions.ipynb)
1. Create a pandas DataFrame manually.
2. Handle missing values with `fillna()`.
3. Sort a DataFrame by a column.
4. Find mean, median and mode of numeric columns.

### 2. [Week 1 Project — Analyze Student Marks Dataset](02_week_1_student_marks_project.ipynb)
- **Objective:** Learn Pandas + NumPy + basic data cleaning.
- **Dataset:** [Students Performance in Exams (Kaggle)](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams),
  included here as `StudentsPerformance.csv` (1,000 students, 8 columns:
  gender, race/ethnicity, parental level of education, lunch, test
  preparation course, math score, reading score, writing score).
- **Tasks:** Clean missing data · Calculate average, maximum and minimum
  scores · Display results using Pandas.

## Key results

| Subject | Average | Median | Maximum | Minimum |
|---------|---------|--------|---------|---------|
| Math    | 66.09   | 66     | 100     | 0       |
| Reading | 69.17   | 70     | 100     | 17      |
| Writing | 68.05   | 69     | 100     | 10      |

- The dataset had no missing values or duplicate rows; the cleaning steps
  in the notebook verify this and fill any missing values with the median
  (numeric) or mode (text) using `fillna()`.
- Reading is the strongest subject on average, Math the weakest.
- Students who completed the test preparation course averaged about
  7.6 marks higher overall than those who did not.

Both notebooks are already executed, so the answers are visible directly
on GitHub without running anything.
