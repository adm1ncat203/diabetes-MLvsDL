# A Comparative Study of Machine Learning and Deep Learning Models for Diabetes Risk Prediction

## Project Overview
This project investigates and compares the performance of **machine learning models** and **deep learning models** for predicting diabetes risk using a **large-scale, imbalanced health survey dataset**.  

The study aims to evaluate the effectiveness of different approaches in handling imbalanced data, learning complex patterns, and achieving reliable predictions for early detection of diabetes risk.

The work is based on the **CDC BRFSS 2015 Diabetes Health Indicators Dataset**, which contains survey responses related to lifestyle, demographics, and health conditions.

---

## Project Structure
```bash
.
├── dataset/
│ └── diabetes_binary_health_indicators_BRFSS2015.csv  # Original dataset
├── diabetes_ml_dl_comparison.ipynb  # Main Jupyter Notebook
├── requirements.txt  # Python dependencies
```

---

## Requirements
The project was implemented in Python using the following key libraries:

- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- xgboost
- torch

Install dependencies with:
```bash
pip install -r requirements.txt
```

## Dataset
**Source**: [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

**File**: `diabetes_binary_health_indicators_BRFSS2015.csv`

**Type**: Binary classification (0 = no diabetes, 1 = diabetes)

**Features**: Demographic, behavioral, and health indicators

**Target**: Diabetes status (binary)

## How to Run

1. Clone this repository or download the project files.
2. Ensure the dataset file is located in the `dataset/` folder.
3. Open the Jupyter notebook: `diabetes_ml_dl_comparison.ipynb`
4. Run all cells to reproduce preprocessing, training, evaluation, and results.

## Notes

- This project is part of a **comparative study** for a Master's dissertation.
- The results shows the strengths and limitations of machine learning vs. deep learning approaches in diabetes risk prediction.
- Future work may focus on **advanced imbalance handling techniques** (cost-sensitive learning) and **model interpretability** (e.g., SHAP, LIME).