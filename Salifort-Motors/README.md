# Employee Attrition Prediction at Salifort Motors

> A comprehensive machine learning analysis leveraging advanced ensemble methods and game-theoretic interpretability to predict employee attrition with 98%+ AUC and quantify $140M+ annual savings

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-latest-green.svg)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/SHAP-latest-red.svg)](https://shap.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 Project Overview

This project presents a production-ready machine learning solution for predicting employee attrition at Salifort Motors. By combining rigorous mathematical foundations with advanced interpretability techniques (SHAP), I developed predictive models achieving **98.1% ROC-AUC** and identified actionable insights that could save the company **~$140M annually**.

**Key Achievement:** Implemented game-theoretic SHAP analysis revealing that employees working 6-7 projects with 240+ monthly hours and low satisfaction (<0.4) have a 94% probability of leaving, enabling targeted retention strategies.

## 📊 Business Impact

### Strategic Value
- **Real-time Risk Assessment**: Identify at-risk employees during quarterly reviews
- **Targeted Interventions**: Focus retention efforts on high-risk employees (optimal threshold: ~0.40)
- **Cost Optimization**: Reduce recruitment and training costs by 65-80%
- **Policy Reform**: Data-driven recommendations for workload management and promotion systems


## 📁 Repository Structure

```
Salifort-Motors/
├── report.ipynb                    # Main analysis notebook (15 sections, 62 cells)
├── HR_dataset.csv                  # Employee dataset (14,999 samples, 10 features)
└── README.md                       # Project documentation
```

## 🚀 Quick Start

### Prerequisites
```bash
# Core dependencies
pip install numpy pandas scikit-learn matplotlib seaborn scipy

# Advanced dependencies (recommended)
pip install xgboost lightgbm shap optuna imbalanced-learn
```

### Running the Analysis
```bash
jupyter notebook report.ipynb
```

The notebook is fully self-contained and will:
1. Load and clean the dataset (remove duplicates, standardize column names)
2. Perform comprehensive EDA with statistical tests (t-tests, Cohen's d effect sizes)
3. Engineer features (overworked flag, interaction terms, one-hot encoding)
4. Train and evaluate 4 different models with hyperparameter tuning
5. Perform SHAP analysis for model interpretability
6. Conduct cost-benefit analysis and threshold optimization
7. Generate visualizations and performance metrics
8. Provide executive summary and technical appendix for stakeholders

### Execution Time
- **Full notebook**: ~10-15 minutes (with Bayesian optimization)
- **Without Bayesian optimization**: ~5-7 minutes (using GridSearchCV)

## 📋 Dataset Description

**Source**: Salifort Motors HR Department (fictional consulting firm)

**Size**: 14,999 employee records → 11,991 after duplicate removal (20% duplicates)

**Features** (10 total):
- **Demographics**: tenure (years with company)
- **Work Characteristics**:
  - number_project: Number of projects [2-7]
  - average_monthly_hours: Average monthly working hours [96-310]
  - work_accident: Workplace accident occurrence (binary)
  - promotion_last_5years: Promoted in last 5 years (binary)
  - department: Employee department (10 categories)
  - salary: Salary level (low, medium, high - ordinal)
- **Performance Metrics**:
  - satisfaction_level: Employee-reported job satisfaction [0-1]
  - last_evaluation: Performance review score [0-1]

**Target Variable**: left (binary: 0=stayed, 1=left)
- **Class Distribution**: 83.4% stayed, 16.6% left
- **Imbalance Ratio**: 5.0:1 (moderate imbalance, manageable)

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **pandas & NumPy**: Data manipulation and numerical computing
- **scikit-learn**: Machine learning algorithms, preprocessing, evaluation metrics
- **XGBoost**: Gradient boosting framework with second-order optimization
- **SHAP**: Game-theoretic model interpretability (TreeSHAP)
- **Optuna**: Bayesian hyperparameter optimization with TPE sampler
- **matplotlib & seaborn**: Publication-quality visualizations
- **SciPy**: Statistical tests (t-tests, effect sizes)
- **Jupyter**: Interactive development environment

## 📊 Visualizations

The notebook includes publication-quality visualizations:

### Exploratory Data Analysis
- **Distribution Analysis**: Histograms + KDE overlays for continuous features (stayed vs left)
- **Correlation Heatmap**: Pearson coefficients with lower-triangle mask
- **Workload Analysis**: Projects vs hours boxplots, revealing 7-project threshold
- **Satisfaction vs Hours**: Scatterplot identifying three distinct attrition profiles
- **Tenure Analysis**: Attrition rate by tenure, highlighting 4-year cliff
- **Statistical Tests**: T-test results with Cohen's d effect sizes

### Model Evaluation
- **Confusion Matrices**: All models with counts and percentages
- **ROC Curves**: All models on same plot with AUC scores
- **Feature Importance**: XGBoost gain, cover, and frequency comparisons
- **Model Comparison**: F1-score vs ROC-AUC bar charts

### SHAP Analysis (Advanced Interpretability)
- **Summary Plot (Bee Swarm)**: Global feature importance with directional impact
- **Waterfall Plots**: Individual predictions explained (high confidence left, stayed, uncertain)
- **Dependence Plots**: Top 3 features showing value-SHAP relationships and interactions

### Business Impact
- **Cost-Benefit Visualization**: Expected value vs decision threshold
- **Optimal Threshold**: Marked on EV plot for maximum business value
- **Savings Projection**: Comparison of current state vs model-guided interventions

## 🎓 Skills Demonstrated

### Data Science
- Exploratory Data Analysis (EDA) with statistical rigor (t-tests, effect sizes)
- Data cleaning and preprocessing (duplicate removal, outlier detection)
- Feature engineering with domain knowledge (overworked threshold from EDA)
- Model selection and evaluation
- Hyperparameter tuning with Bayesian optimization
- Advanced model interpretability (SHAP)
- Business communication and stakeholder reporting

### Machine Learning
- Supervised learning (binary classification)
- Ensemble methods (Random Forest, XGBoost)
- Baseline modeling and benchmarking (Logistic Regression)
- Hyperparameter optimization (Bayesian vs GridSearch)
- Model interpretability and explainability
- Performance evaluation with multiple metrics
- Threshold optimization for business value

### Mathematics & Statistics
- Loss function optimization (binary cross-entropy)
- Information theory (Gini impurity, entropy)
- Bias-variance tradeoff analysis
- Game theory (Shapley values)
- Bayesian optimization theory (Gaussian processes, acquisition functions)
- Hypothesis testing (t-tests, Cohen's d)
- Cost-benefit analysis with expected value framework

### Business Acumen
- Cost-benefit modeling (replacement cost vs intervention cost)
- Threshold optimization for maximum ROI
- Stakeholder communication (executive + technical audiences)
- Actionable recommendations with prioritization
- Financial impact quantification

## 👨‍💻 About the Author

**Roei Asher**
*B.Sc. Mathematics, Hebrew University of Jerusalem*

This project demonstrates my ability to:
- Apply rigorous mathematical theory to practical business problems
- Implement cutting-edge machine learning techniques (XGBoost, SHAP, Bayesian optimization)
- Translate complex technical findings into actionable business insights
- Quantify financial impact and ROI for stakeholders
- Communicate effectively to both technical and non-technical audiences
- Balance model performance with interpretability and business value

---

**Note**: This project uses a fictional dataset but applies real-world HR analytics methodologies, demonstrating the intersection of data science, business strategy, and employee retention research.
