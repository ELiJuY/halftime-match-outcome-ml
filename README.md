# Halftime Match Outcome Prediction using Supervised Learning

## Overview

This project explores the use of supervised machine learning techniques to predict full-time football match outcomes using only half-time statistics.

The study is based on two consecutive LaLiga seasons (2023–2024 and 2024–2025) and evaluates multiple classification models under a multiclass setting.

The objective is to assess how informative half-time performance indicators are for predicting final match results.

---

## Technical Report

A detailed technical report describing the dataset, methodology, model evaluation and conclusions is available in:

📄 `report/Technical_Report.pdf`

The report includes:

- Dataset description and feature engineering
- Model comparison and evaluation metrics
- Confusion matrices and ROC analysis
- Precision–Recall analysis
- Discussion of results and limitations

For a complete explanation of the experimental setup and findings, please refer to the full report.

---

## Problem Formulation

- **Task:** Multiclass classification  
- **Target variable:** Full Time Result (FTR)  
  - H → Home win  
  - D → Draw  
  - A → Away win  

Only information available at half-time is used in order to avoid information leakage.

---

## Dataset

The dataset consists of match statistics from two LaLiga seasons. Each row corresponds to one match.

### Input Features

Original half-time statistics:

- Goals (HTHG, HTAG)
- Shots (HS, AS)
- Shots on target (HST, AST)
- Fouls (HF, AF)
- Corners (HC, AC)
- Yellow and red cards (HY, AY, HR, AR)

Derived features include differences between home and away team statistics:

- Goal difference at half-time
- Shot difference
- Shot-on-target difference
- Foul difference
- Corner difference
- Card difference

---

## Machine Learning Pipeline

### Data Preparation
- Two seasons merged into a single dataset
- Stratified 70/30 train-test split
- Feature engineering based on relative performance
- Fixed random seed for reproducibility

### Models Evaluated
- Logistic Regression
- Random Forest
- Gradient Boosting

### Evaluation Metrics
- Confusion matrices
- Precision, Recall, F1-score
- ROC curves (One-vs-Rest strategy)
- Macro-averaged ROC AUC
- Precision–Recall curves

---

## Results

Macro ROC AUC comparison:

- Logistic Regression: **0.812**  
- Random Forest: **0.769**  
- Gradient Boosting: **0.758**

Logistic Regression achieved the best overall balance between interpretability and performance.

Draws were consistently the most difficult class to predict due to inherent match uncertainty.

---

## Project Structure
```
halftime-match-outcome-ml/
│
├── data/
│ ├── season-2324.csv
│ └── season-2425.csv
│
├── notebooks/
│ └── halftime_match_outcome_prediction.ipynb
│
├── report/
│ └── Technical_Report.pdf
│
├── requirements.txt
└── README.md
```
---
## Reproducibility

### Installation

Clone the repository and install dependencies:

```pip install -r requirements.txt```

### Run

Open the main notebook:

```notebooks/halftime_match_outcome_prediction.ipynb```


---

## Future Improvements

- Hyperparameter optimization
- Incorporation of contextual pre-match variables
- Feature importance and interpretability analysis
- Temporal modeling approaches
- SHAP-based explainability analysis

---

## Authors

- Miguel Muñoz Ramos  
- Luis Pérez López  
- Elías Cobas Pascual  

*Project developed as part of a supervised learning coursework assignment.*
