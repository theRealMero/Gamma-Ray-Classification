# Gamma vs Hadron Particle Classification

This project uses the [MAGIC Gamma Telescope] dataset to classify gamma and hadron particles based on atmospheric Cherenkov radiation measurements.

## Project Goals

- Perform Exploratory Data Analysis (EDA)
- Clean the dataset and remove outliers
- Compare multiple machine learning models (KNN, SVM, Naive Bayes, etc.)
- Use ROC-AUC to evaluate model performance
- Tune Random Forest hyperparameters using RandomizedSearchCV
- Identify the best-performing model for classification

---

## Dataset Overview

- **Source**: UCI / Kaggle MAGIC Gamma Telescope dataset
- **Features**: 10 numerical predictors related to particle properties
- **Target**: Binary class — `g` (gamma) vs `h` (hadron), converted to `1` and `0`

---

## EDA Highlights

- Distribution plots, KDE, and boxplots to visualize data spread and detect outliers
- Correlation heatmaps before and after outlier removal
- Class imbalance analysis

---

## Preprocessing

- Outlier removal using the IQR method
- Feature scaling using `StandardScaler`
- Train-test split and validation set creation

---

## Models Evaluated

- **K-Nearest Neighbors**
- **Support Vector Machine** (Linear, RBF, Poly)
- **Naive Bayes** (Gaussian, Bernoulli)
- **Decision Tree**
- **Random Forest**
- **Logistic Regression**

Evaluation metric: **ROC-AUC Curve**

---

## Best Model: Random Forest

- Tuned using `RandomizedSearchCV` over 300 iterations
- Grid included: estimators, depth, split size, feature selection, and criteria
- Achieved the highest ROC-AUC and classification accuracy