# Airline Customer Satisfaction Prediction

> An in-depth machine learning analysis leveraging tree-based ensemble methods to predict airline customer satisfaction with 95%+ accuracy

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-latest-green.svg)](https://xgboost.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 Project Overview

This project presents a production-ready machine learning solution for predicting airline customer satisfaction using advanced ensemble methods. By combining rigorous mathematical foundations with practical business insights, I developed predictive models achieving **96.1% F1 score** on a dataset of 129,487 customer survey responses.

**Key Achievement:** Identified inflight entertainment as the dominant predictor of satisfaction, providing actionable intelligence for service improvement initiatives.

## 📊 Business Impact

### Strategic Value
- **Real-time Risk Assessment**: Identify at-risk customers during booking/check-in
- **Resource Optimization**: Focus improvements on high-impact service areas (seat comfort, online boarding)
- **Customer Retention**: Enable proactive outreach to predicted dissatisfied customers
- **Revenue Protection**: Reduce churn among high-value customer segments

### Performance Metrics
| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| **XGBoost (Tuned)** | **95.8%** | **96.8%** | **95.5%** | **96.1%** | **99.4%** |
| Random Forest (Tuned) | 95.6% | 96.3% | 95.7% | 96.0% | 99.3% |
| Decision Tree (Tuned) | 94.6% | 95.8% | 94.2% | 95.0% | 97.7% |
| Logistic Regression (Baseline) | 83.3% | 84.6% | 85.1% | 84.9% | 90.8% |

## 🔬 Technical Highlights

### Mathematical Rigor (I love this part)
Every analysis problem is its own beast. Sure, many workflows can be repeated for similar tasks. But without truly understanding the theory behind the scenes results can be misunderstood, skewed, or even completely false. In this report I demonstrate knowledge of various concepts including:

- **Bias-Variance Decomposition**: Theoretical proof of why ensemble methods reduce variance by factor $\frac{1}{M}$
- **Loss Function Optimization**: Binary cross-entropy with mathematical formulation and interpretation
- **Splitting Criteria**: Comparison of Gini impurity vs. Entropy with mathematical proofs
- **Gradient Boosting Theory**: Derivation of XGBoost objective function with second-order Taylor expansion
- **Statistical Testing**: McNemar's test for model comparison with formal hypothesis testing

### Techniques
- **Baseline Modeling**: Logistic regression baseline for performance benchmarking
- **Ensemble Methods**: Random Forest (bagging) and XGBoost (gradient boosting)
- **Hyperparameter Optimization**: Randomized grid search with 5-fold cross-validation
- **Model Interpretability**: Feature importance analysis, ROC curves, Precision-Recall curves
- **Statistical Validation**: Chi-square tests, McNemar's test, cross-validation theory

### Feature Engineering
- **One-hot encoding** for categorical variables (Gender, Customer Type, Travel Type, Class)
- **Stratified sampling** to maintain class balance (54.7% satisfied)
- **Feature standardization** for distance-based models
- **Correlation analysis** with Pearson coefficients and heatmap visualization

## 📁 Repository Structure

```
Invistico-Airline/
├── report.ipynb                    # Main analysis notebook
├── Invistico_Airline.csv           # Dataset (129,487 samples, 23 features, 12.61 MB)
├── xgb_cv.sav                      # Trained XGBoost model (pickle format) - Will appear after running
└── README.md                       # Project documentation
```

## 🚀 Quick Start

### Prerequisites
```bash
pip install numpy pandas scikit-learn matplotlib seaborn xgboost scipy jupyter
```

### Running the Analysis
```bash
jupyter notebook report.ipynb
```

The notebook is fully self-contained and will:
1. Load and clean the dataset
2. Perform comprehensive EDA with statistical tests
3. Train and evaluate 4 different models
4. Generate visualizations and performance metrics
5. Provide executive summary and technical appendix

## 📋 Dataset Description

**Source**: [Kaggle - Airlines Customer Satisfaction](https://www.kaggle.com/datasets/yakhyojon/customer-satisfaction-in-airline)

**Size**: 129,487 responses (after cleaning 0.3% missing values)

**Features** (23 total):
- **Demographics**: Age, Gender, Customer Type
- **Flight Details**: Distance, Class, Travel Type
- **Service Ratings** (0-5 scale): 14 dimensions including seat comfort, food, entertainment, wifi, cleanliness
- **Operational**: Departure delay, Arrival delay

**Target Variable**: Satisfaction (binary: satisfied/dissatisfied)
- **Class Distribution**: 54.7% satisfied, 45.3% dissatisfied (moderate imbalance)

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **pandas & NumPy**: Data manipulation and numerical computing
- **scikit-learn**: Machine learning algorithms and evaluation metrics
- **XGBoost**: Gradient boosting framework
- **matplotlib & seaborn**: Data visualization
- **SciPy, Statsmodels**: Statistical tests (chi-square, McNemar's)
- **Jupyter**: Interactive development environment

## 📊 Visualizations

The notebook includes professional-grade visualizations:
- **Correlation Heatmaps**: Pearson coefficients for service features
- **Distribution Analysis**: Histograms and KDE plots for all features
- **Pair Plots**: Multi-dimensional feature relationships colored by satisfaction
- **ROC Curves**: Model comparison with AUC scores
- **Precision-Recall Curves**: Performance analysis for imbalanced data
- **Feature Importance Charts**: Ranked predictors for business insights
- **Confusion Matrices**: Classification performance breakdown
- **Decision Tree Visualization**: Interpretable rule structure

## 🎓 Skills Demonstrated

### Data Science
- Exploratory Data Analysis (EDA) with statistical testing
- Feature engineering and preprocessing
- Model selection and evaluation
- Hyperparameter tuning and cross-validation
- Bias-variance tradeoff analysis
- Model interpretability and business communication

### Machine Learning
- Supervised learning (classification)
- Ensemble methods (bagging, boosting)
- Tree-based algorithms (Decision Tree, Random Forest, XGBoost)
- Baseline modeling and benchmarking
- ROC-AUC and Precision-Recall analysis

### Mathematics & Statistics
- Loss function optimization
- Information theory (entropy, information gain)
- Probability and statistics
- Hypothesis testing (chi-square, McNemar's)
- Cross-validation theory
- Gradient descent and second-order methods


## 👨‍💻 About the Author

**Roei Asher**
*B.Sc. Mathematics, Hebrew University of Jerusalem*

This project demonstrates my ability to:
- Apply rigorous mathematical theory to practical business problems
- Communicate complex technical concepts to diverse audiences
- Build machine learning solutions
- Translate data insights into actionable business recommendations
