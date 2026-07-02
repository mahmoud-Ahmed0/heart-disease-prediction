# Heart Disease Prediction

## Goal
Predict whether a patient has heart disease (presence vs. absence) based on 13 clinical features, using supervised machine learning classification.

## Dataset
Statlog (Heart) Dataset — 270 patient records with features such as age, sex, chest pain type, resting blood pressure, cholesterol, max heart rate, and more. Target variable: `heart disease` (0 = absence, 1 = presence).

## Workflow
1. Exploratory Data Analysis (EDA)
2. Data Cleaning & Preprocessing (missing values, duplicates, outlier removal, feature scaling)
3. Model Training
4. Model Evaluation

## Models Used
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Results
Random Forest performed best overall, achieving the highest ROC-AUC score on the test set (~0.92), with strong precision and recall for detecting heart disease. Logistic Regression also generalized well, while the Decision Tree showed signs of overfitting (high train accuracy, lower test accuracy).

## Files
- `Heart_Disease_Compact_Project.ipynb` — full notebook with EDA, preprocessing, modeling, and evaluation
- `dataset_heart.csv` — dataset used in this project

## How to Run
1. Clone this repository
2. Open `Heart_Disease_Compact_Project.ipynb` in Jupyter Notebook or Google Colab
3. Make sure `dataset_heart.csv` is in the same folder
4. Run all cells
