# Chronic Kidney Disease (CKD) — Exploratory Data Analysis & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📋 Project Overview

This project performs a comprehensive exploratory data analysis (EDA) and preprocessing
pipeline on the **UCI Chronic Kidney Disease dataset** (400 patients, 24 clinical features).
The goal is to identify the most discriminating biomarkers for CKD classification and prepare
a clean, model-ready dataset for downstream machine learning.

## 🎯 Objectives

- Import and validate the UCI CKD dataset via the `ucimlrepo` API
- Identify and handle 1,012 missing values across 24 features
- Engineer clinically meaningful features (eGFR, CKD stage, BP category)
- Identify top predictive biomarkers using correlation analysis and mutual information
- Produce a clean dataset ready for machine learning model development

## 📊 Key Findings

| Metric | CKD Patients | Non-CKD Patients |
|--------|-------------|-----------------|
| Hemoglobin (g/dL) | 10.99 ± 2.10 | 15.08 ± 1.36 |
| Packed Cell Volume (%) | 34.53 ± 6.70 | 46.14 ± 4.25 |
| Serum Creatinine (mg/dL) | 4.35 ± 6.79 | 0.94 ± 0.47 |
| Blood Pressure (mmHg) | 79.50 ± 14.94 | 71.42 ± 8.51 |
| Mean Age (years) | 54.4 ± 17.1 | 46.5 ± 15.6 |

**Top 3 features correlated with CKD diagnosis:**
1. Hemoglobin — r = 0.730
2. Albuminuria — r = 0.727
3. Specific Gravity — r = 0.699

**Top features by Mutual Information Score:**
1. Hemoglobin (0.4426)
2. Packed Cell Volume (0.4231)
3. Red Blood Cell Count (0.4012)

## 🗂️ Dataset

- **Source:** [UCI Machine Learning Repository — Chronic Kidney Disease (ID: 336)](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease)
- **Records:** 400 patients
- **Features:** 24 clinical attributes (integer, continuous, categorical, binary)
- **Target:** Binary — `ckd` / `notckd`
- **Class distribution:** 62.5% CKD, 37.5% Non-CKD

## 🛠️ Methods

### Data Cleaning
- Standardized column names and target labels (handled `ckd\t` encoding artifact)
- Imputed numerical missing values with column means
- Imputed categorical missing values with column mode
- Eliminated all 1,012 missing values post-cleaning

### Feature Engineering
- **eGFR** (estimated Glomerular Filtration Rate) — simplified CKD-EPI formula
- **CKD Stage** — categorized into Stages 1–5 based on eGFR thresholds
- **BP Category** — Low / Normal / Pre-High / High
- **Age Group** — Young / Middle-aged / Senior / Elder
- **Albuminuria Indicator** — binary flag (albumin > 0)

### Feature Selection
- Pearson correlation with target variable
- Mutual Information scores via `sklearn.feature_selection`
- Final feature set: 36 columns (after one-hot encoding)

## 📁 Repository Structure
