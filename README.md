📊Student Performance Prediction
Overview

This project uses the UCI Student Performance dataset to analyze and predict secondary school students’ final grades (G3) based on their background, study habits, family context, and lifestyle.
The dataset includes both Mathematics and Portuguese course students.

Dataset

Source: UCI Machine Learning Repository – Student Performance

🖊Key features:

Demographics: sex, age, address, family size, parental jobs/education

Study habits: study time, failures, absences, past grades (G1, G2)

Support: school/family support, paid classes, activities, internet access

Lifestyle: free time, going out, alcohol use, health, romantic status

Target: Final grade (G3), scaled 0–20.

🛠Workflow

✂Data Cleaning & Preprocessing

Separated numeric, binary, and categorical features

Encoded binary & categorical variables

Scaled numeric features

🔎Exploratory Data Analysis

Correlation heatmaps (grades vs. study, alcohol, absences)

Distribution of grades and categorical factors

📉Modeling

Regression models (Linear Regression, Random Forest, etc.)

Evaluation using RMSE and R²

📄Results

RMSE = 2.3
→ On average, predictions are about 2 grade points away from actual values (out of 20).

R² = 0.73
→ Model explains about 73% of grade variation.

Interpretation:
The model captures most of the important factors (study habits, family support, prior grades), but ~26% remains unexplained due to unobserved influences (motivation, teaching quality, exam-day conditions, etc.).

Purpose

Understand which factors most affect student success

Provide insights for schools, parents, and policymakers

Demonstrate machine learning workflow on educational data

Author:
Sonia Firdous🙋‍♀️
