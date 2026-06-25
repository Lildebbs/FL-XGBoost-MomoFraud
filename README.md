# FL-XGBoost: Focal-Loss-Engineered Gradient Boosting 
# for Mobile Money Fraud Detection in Ghana

## Author
Kwabena Gyamfi Debrah | Student ID: 20126967
Department of Computer Science, KNUST
Supervisor: Dr. E. T. Kodjo

## Overview
This repository contains the code for FL-XGBoost, 
an XGBoost variant with a custom focal-loss objective 
function (α=0.25, γ=2.0) engineered for extreme class 
imbalance (<0.05% fraud) in Ghanaian Mobile Money 
transaction data.

## Repository Structure
FL-XGBoost-MoMoFraud/
├── data/               # Data loading scripts (no raw data)
├── notebooks/
│   ├── 01_baselines.ipynb
│   ├── 02_fl_xgboost.ipynb
│   └── 03_evaluation.ipynb
├── src/
│   └── focal_loss.py   # Custom loss function
├── requirements.txt
└── README.md

## Requirements
See requirements.txt

## Reproducibility
Fixed seed: SEED = 422026
Python 3.10.12 | XGBoost 2.0.3 | scikit-learn 1.4.0

## Ethics
Approved by KNUST CHRPE. Reference No: [to be inserted]

## License
MIT