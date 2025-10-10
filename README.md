# Data Analysis Examples

> A comprehensive collection of advanced data science and machine learning projects demonstrating knowledge in supervised learning, unsupervised learning, model interpretability, and business analytics

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-latest-green.svg)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/SHAP-latest-red.svg)](https://shap.readthedocs.io/)
[![Optuna](https://img.shields.io/badge/Optuna-latest-blue.svg)](https://optuna.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 Examples Overview

This repository showcases four data science projects, each demonstrating advanced machine learning techniques, rigorous mathematical foundations, and strong business acumen. All projects have been developed with a focus on:

- **Mathematical Rigor**: Full derivations and theoretical foundations for all models
- **Advanced Techniques**: XGBoost, SHAP analysis, Bayesian optimization, SMOTE, ensemble methods
- **Model Interpretability**: Game-theoretic explanations (Shapley values) for stakeholder trust
- **Business Impact**: Quantified ROI and actionable recommendations

**Author**: Roei Asher | B.Sc. Mathematics, Hebrew University of Jerusalem

---

## 📊 Projects

### 1. [Invistico-Airline: Customer Satisfaction Prediction](./Invistico-Airline/)

**Problem**: Predict airline customer satisfaction to prioritize service improvements

**Dataset**: 129,487 passengers | 23 features | Binary classification

**Key Achievement**: 96.1% F1-score with XGBoost, identifying inflight entertainment as dominant satisfaction driver

**Techniques**:
- Ensemble methods: Logistic Regression, Decision Tree, Random Forest, XGBoost
- Hyperparameter tuning with RandomizedSearchCV
- Feature importance analysis
- ROC-AUC optimization (99.4%)
- Statistical testing (chi-square, McNemar's test)

**Business Impact**: Actionable insights for service improvement prioritization

---

### 2. [Penguins: Clustering Analysis](./Penguins/)

**Problem**: Discover natural groupings in Antarctic penguin morphological data using unsupervised learning

**Dataset**: 344 penguins | 7 features | Unsupervised clustering

**Key Achievement**: Implemented 5 clustering algorithms with comprehensive comparison framework, identifying 6 optimal clusters (3 species × 2 sexes) with 94% biological validation

**Techniques**:
- **5 Clustering Algorithms**: K-means, Hierarchical (Ward), Spectral, DBSCAN, GMM
- Algorithm selection framework (6 criteria × 8 scenarios)
- PCA dimensionality reduction (88% variance explained)
- Mathematical foundations for all algorithms
- Silhouette analysis and elbow method
- Biological validation against species labels

**Business Impact**: Automated species/sex classification for conservation research, reproducible framework for ecological studies

---

### 3. [Salifort-Motors: Employee Attrition Prediction](./Salifort-Motors/)

**Problem**: Predict employee turnover to enable proactive retention strategies

**Dataset**: 14,999 employees | 10 features | Binary classification

**Key Achievement**: 98.1% ROC-AUC with SHAP analysis, quantifying **~$140M annual savings** through targeted retention

**Techniques**:
- **XGBoost** with second-order Taylor expansion
- **SHAP Analysis**: TreeExplainer, summary plots, waterfall plots, dependence plots
- **Bayesian Optimization** (optional) for hyperparameter tuning
- Cost-benefit analysis with threshold optimization
- Stakeholder reports (executive + technical)

**Business Impact**:
- Identified critical factors: 7-project threshold (100% attrition), 4-year tenure cliff
- Tiered intervention strategy
- ~$140M projected annual savings (65-80% cost reduction)

---

### 4. [Waze: User Churn Prediction](./Waze/)

**Problem**: Predict navigation app user churn to implement proactive retention campaigns

**Dataset**: 14,999 users | 13 features | Binary classification with severe class imbalance (82:18)

**Key Achievement**: Improved recall from 16.6% baseline to **35.4%** using SMOTE and Bayesian optimization, generating **$1.84M annual value** (scaled)

**Techniques**:
- **Class Imbalance Handling**: SMOTE, aggressive class weighting, threshold optimization
- **Bayesian Optimization**: Optuna with TPE sampler (250 trials), 10-100x faster than GridSearchCV
- **SHAP Analysis**: Feature importance, individual predictions, interaction effects
- **Threshold Optimization**: Expected value maximization with business costs

**Business Impact**:
- Net value: $10,500 per 2,860 users (~$1.84M scaled to 1M users)
- Tiered intervention strategy (high/medium/low risk)
- Optimal threshold: 0.35 (vs default 0.5) for 42% recall

---

## 🔬 Technical Highlights

### Mathematical Foundations Demonstrated

Across all projects, I demonstrate deep understanding of:

- **Optimization Theory**: Gradient descent, second-order methods, Taylor expansion
- **Linear Algebra**: Eigendecomposition, PCA, covariance matrices, kernel methods
- **Probability & Statistics**: MLE, Bayesian inference, hypothesis testing, effect sizes
- **Information Theory**: Entropy, Gini impurity, information gain, mutual information
- **Game Theory**: Shapley values, cooperative game theory for feature attribution
- **Numerical Methods**: Iterative algorithms, convergence proofs, computational complexity

### Advanced ML Techniques Matrix

| Technique | Projects | Description |
|-----------|----------|-------------|
| **XGBoost** | Invistico, Salifort, Waze | Gradient boosting with second-order optimization |
| **SHAP Analysis** | Salifort, Waze | Game-theoretic model interpretability |
| **Bayesian Optimization** | Salifort, Waze | Optuna with TPE sampler for hyperparameter tuning |
| **SMOTE** | Waze | Synthetic oversampling for class imbalance |
| **Clustering** | Penguins | K-means, Hierarchical, Spectral, DBSCAN, GMM |
| **Ensemble Methods** | All | Random Forest, XGBoost, LightGBM, stacking |
| **PCA** | Penguins | Dimensionality reduction for visualization |
| **Cost-Benefit Analysis** | Salifort, Waze | Threshold optimization, expected value maximization |

---

## 🛠️ Technologies & Tools

### Core Stack
- **Python 3.8+** | **Jupyter Notebooks** | **pandas & NumPy** | **scikit-learn**

### Advanced ML
- **XGBoost** | **LightGBM** | **Optuna** | **SHAP** | **imbalanced-learn**

### Visualization & Analysis
- **matplotlib & seaborn** | **Plotly** | **SciPy** | **statsmodels**

---

## 🎓 Skills Demonstrated

### Data Science
✅ EDA with statistical rigor | ✅ Feature engineering | ✅ Model evaluation | ✅ Cross-validation

### Machine Learning
✅ Supervised & unsupervised learning | ✅ Ensemble methods | ✅ Bayesian optimization | ✅ SHAP interpretability

### Mathematics & Statistics
✅ Optimization theory | ✅ Linear algebra | ✅ Game theory | ✅ Hypothesis testing

### Business & Communication
✅ Cost-benefit analysis | ✅ Stakeholder reports | ✅ Production planning | ✅ Data storytelling

---

## 📁 Repository Structure

```
Data-Analysis-Examples/
├── README.md                          # This file
├── Invistico-Airline/
│   ├── report.ipynb                   # 3.4 MB
│   ├── README.md                      # 7.2 KB
│   └── Invistico_Airline.csv          # 13 MB
├── Penguins/
│   ├── report.ipynb                   # 1.4 MB
│   ├── README.md                      # 9.6 KB
│   └── penguins.csv                   # 14 KB
├── Salifort-Motors/
│   ├── report.ipynb                   # 4.8 MB
│   ├── README.md                      # 8.1 KB
│   └── HR_dataset.csv                 # 539 KB
└── Waze/
    ├── report.ipynb                   # 2.8 MB
    ├── README.md                      # 13 KB
    └── waze_dataset.csv               # 1.2 MB
```

---

### Execution Times

| Project | Time | Notes |
|---------|------|-------|
| Invistico-Airline | 10-15 min | Large dataset |
| Penguins | 5-10 min | 5 clustering algorithms |
| Salifort-Motors | 15-20 min | With SHAP |
| Waze | 25-35 min | With Bayesian optimization |

---

## 👨‍💻 About the Author

**Roei Asher** | B.Sc. Mathematics, Hebrew University of Jerusalem

---

**Last Updated**: October 2025
