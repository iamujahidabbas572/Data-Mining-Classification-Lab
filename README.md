# Data Mining Classification Lab

This repository contains Python scripts implementing various classification models (Naive Bayes, Decision Trees) on different datasets. It is part of a Data Mining / Machine Learning lab assignment.

## Overview

The repository consists of three main Python scripts, each solving a specific classification problem:

### 1. Adult Income Prediction (`q1.py`)
- **Dataset:** Adult Income dataset (fetched dynamically from OpenML)
- **Model:** Gaussian Naïve Bayes
- **Description:** Predicts whether an individual's income exceeds $50K/yr based on census data. The script performs data preprocessing, trains a Gaussian Naive Bayes classifier, evaluates it using metrics like Accuracy, Precision, Recall, F1-Score, and ROC-AUC. It also includes 10-fold cross-validation and feature importance analysis based on variance ratio.

### 2. Car Evaluation (`q2.py`)
- **Dataset:** UCI Car Evaluation Dataset (fetched dynamically from the UCI Machine Learning Repository)
- **Model:** Decision Tree Classifier
- **Description:** Classifies cars into acceptable/unacceptable categories based on attributes like buying price, maintenance, doors, etc. The script trains two Decision Tree models using different splitting criteria: **Gini Index** and **Entropy**. It compares their performance and tree complexity, and generates visualizations for confusion matrices and feature importances.

### 3. Diabetes Prediction (`q3.py`)
- **Dataset:** `Diabetes.csv` (local file included in the repository)
- **Model:** Decision Tree Classifier (with GridSearchCV)
- **Description:** Predicts the onset of diabetes based on medical diagnostic measures. Handles missing data (e.g., zeros in blood pressure or BMI), trains a basic Decision Tree, and then optimizes it using `GridSearchCV` for hyperparameter tuning. Compares the basic and optimized models and extracts key feature importances (e.g., Glucose, BMI).

## Project Structure
- `q1.py` - Script for Adult Income classification.
- `q2.py` - Script for Car Evaluation classification.
- `q3.py` - Script for Diabetes prediction.
- `Diabetes.csv` - Dataset used in `q3.py`.
- `report.docx` - Detailed report of the findings and model evaluations.
- `*.png` - Generated plots for data distribution, confusion matrices, and feature importances.

## Requirements
To run the scripts, you need the following Python libraries installed:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

You can install the dependencies using pip:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## Usage
Run each script individually using Python:

```bash
python q1.py
python q2.py
python q3.py
```
