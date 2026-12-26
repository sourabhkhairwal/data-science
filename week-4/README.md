# Week 4 — Machine Learning with Python + Final Project

**Topics:** Linear & Logistic Regression, Model Accuracy and Evaluation

## Contents

### 1. [Practice Questions](01_practice_questions.ipynb)
1. Build linear regression for sales prediction.
2. Train logistic regression to classify pass/fail students.
3. Evaluate accuracy using `sklearn.metrics`.
4. Plot predicted vs actual values.

(Sample datasets generated with a fixed seed, since the practice set does
not name a dataset.)

### 2. [Week 4 Project — Titanic Survival Insights](02_week_4_titanic_project.ipynb)
Chosen from the two project options (Titanic / IPL). Deliverables:
- Python notebook with code: `02_week_4_titanic_project.ipynb`
- 5-minute report (PDF): [`week4_titanic_report.pdf`](https://drive.google.com/file/d/1ZGdI-jxEv9FBk2d7_KW5nsFf5jCSVjs9/view?usp=drivesdk) (on Google Drive)
- Dataset: `Titanic-Dataset.csv` (891 passengers, from the Drive link in
  the Week 4 material), included so the notebook runs directly.

## Key results

**Practice:** Sales linear regression R² = 0.934, MAE ≈ 1.06 lakh rupees
(Radio ads strongest per rupee). Pass/fail logistic regression accuracy
83.3% with balanced precision/recall.

**Titanic project:**
- Overall survival **38.4%** (342 of 891).
- Women 74.2% vs men 18.9%; 1st class 63.0%, 2nd 47.3%, 3rd 24.2%.
- 1st-class women 96.8% vs 3rd-class men 13.5%.
- Children survived most (58.0%), seniors least (22.7%); travelling with
  family (50.6%) beat travelling alone (30.4%).
- Logistic regression predicts survival with **80.4% accuracy** on unseen
  passengers.

## Submission links
- GitHub: https://github.com/sourabhkhairwal/data-science/tree/main/week-4
- Google Drive: https://drive.google.com/drive/folders/1lU3G9yY1_a4nQJojNIPimiMRRupt2YNP

Both notebooks are already executed, so the answers are visible directly
on GitHub without running anything.
