🌧️ Rainfall Thresholds for Landslides — Angra dos Reis (RJ, Brazil)
📊 Comparative Analysis of Classical Statistical and Machine Learning Approaches in a Data-Scarce Scenario
🧭 Project Overview
This repository contains all data and scripts used in the scientific article:

“Rainfall Thresholds for Landslides: A Comparative Analysis of Classical Statistical and Machine Learning Approaches in a Data-Scarce Scenario”

The study focuses on the Central Area of Angra dos Reis, a tropical coastal municipality in southeastern Brazil, where intense rainfall and rapid urbanization create high landslide risk.

The repository provides a complete, transparent, and fully reproducible workflow integrating:

🔢 Chi-squared (χ²) test for statistical dependence analysis and isoprobability threshold definition

🤖 Machine Learning algorithms (Random Forest, SVM, Logistic Regression, LightGBM, XGBoost)

📉 Principal Component Analysis (PCA) for dimensionality reduction and multicollinearity handling

⏳ Rainfall accumulation windows from 24h to 240h

✅ Independent validation using landslide events from 2022–2023

📡 Multi-temporal landslide scar inventory from satellite imagery (Sentinel, Landsat, Planet)

Developed with open-source tools, this framework is designed to support operational Landslide Early Warning Systems (LEWS) in data-scarce municipalities.

⚙️ Prerequisites
🔧 Software Requirements
Python 3.10+

QGIS 3.x (optional, for spatial preprocessing)

Google Colab (recommended for notebooks)

📦 Key Python Libraries
pandas, numpy, scikit-learn, xgboost, lightgbm, scipy, matplotlib, seaborn, geopandas

📁 Input Data Required
Landslide Scar Inventory (LSI): 2010–2021 (training) + 2022–2023 (validation)

Daily rainfall records from São Bento rain gauge station (CEMADEN)

Shapefiles of the study area and administrative boundaries

🚀 How to Use This Repository
1️⃣ Data Preprocessing

Assemble landslide and non-landslide days from LSI and rainfall records

Compute cumulative rainfall for moving windows (24h to 240h)

2️⃣ Chi-Squared (χ²) Analysis

Build contingency tables for rainfall period combinations

Calculate contingency coefficients and isoprobability maps

Define rainfall thresholds via spline interpolation

3️⃣ Machine Learning Modeling

Apply PCA to reduce dimensionality of rainfall variables

Train and compare five ML models: RF, SVM, LR, XGBoost, LightGBM

Optimize hyperparameters via GridSearchCV

Handle class imbalance with class_weight='balanced'

4️⃣ Threshold Definition and Evaluation

Select optimal probability threshold (50%)

Evaluate performance: Sensitivity, Specificity, Precision, F1-score, ROC-AUC

Validate with independent 2022–2023 landslide events

📂 Repository Structure
text
├── data/
│   ├── lsi/
│   ├── rainfall/
│   └── validation/
│
├── notebooks/
│   ├── 01_chi_squared_analysis.ipynb
│   ├── 02_pca_preprocessing.ipynb
│   ├── 03_ml_training.ipynb
│   ├── 04_threshold_definition.ipynb
│   └── 05_validation.ipynb
│
├── scripts/
│   ├── chi_squared.py
│   ├── pca_utils.py
│   ├── ml_models.py
│   └── metrics.py
│
├── results/
│   ├── figures/
│   ├── tables/
│   └── thresholds/
│
└── README.md
📊 Key Results
Method	Sensitivity	Precision	F1-Score	ROC-AUC
χ² (24h×96h)	0.246	0.158	0.192	—
Random Forest	0.725	0.951	0.823	0.990
The χ² method is transparent and low-cost, ideal for exploratory analysis and initial calibration

The PCA + Random Forest combination achieved the best predictive performance, suitable for operational LEWS

The 50% probability threshold provided the optimal balance between detection and false alarms

📬 Contact
Amanda Alves da Silva
PhD Candidate in Environmental Engineering • Geological Engineer
Federal University of Rio de Janeiro (UFRJ)
📧 amandaalves@poli.ufrj.br
