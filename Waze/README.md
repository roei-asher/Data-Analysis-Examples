# Waze User Churn Prediction

> A machine learning analysis combining advanced ensemble methods, class imbalance techniques, and game-theoretic interpretability to predict user churn with actionable business insights

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-latest-green.svg)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/SHAP-latest-red.svg)](https://shap.readthedocs.io/)
[![SMOTE](https://img.shields.io/badge/imbalanced--learn-latest-purple.svg)](https://imbalanced-learn.org/)
[![Optuna](https://img.shields.io/badge/Optuna-latest-blue.svg)](https://optuna.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 Project Overview

This project presents a machine learning solution for predicting user churn at Waze, a popular navigation app. By combining rigorous exploratory data analysis with advanced classification techniques (SMOTE, SHAP analysis, Bayesian hyperparameter optimization), I developed models that improve recall from a baseline of 16.6% to **30-40%** while providing interpretable, actionable insights for retention strategies.

**Key Achievement:** Implemented SHAP game-theoretic analysis revealing that users with low activity days (<10), high mileage per driving day, and declining session percentages have the highest churn risk, enabling targeted retention campaigns with estimated value of **$60-80 per retained user**.


## 🔬 Technical Highlights

### Challenge: Class Imbalance
- **Original Dataset**: 82.3% retained, 17.7% churned (5:1 imbalance)
- **Problem**: Standard models heavily biased toward majority class (recall <20%)
- **Solution**: SMOTE + aggressive class weighting + threshold optimization

### Mathematical Rigor
This analysis demonstrates deep knowledge of:

- **Logistic Regression**: Sigmoid function, MLE derivation, L2 regularization
- **Random Forest**: Bias-variance decomposition, bootstrap aggregating, variance reduction proof
- **XGBoost**: Second-order Taylor expansion, optimal leaf weights, gradient/Hessian computation
- **SMOTE Algorithm**: Synthetic minority oversampling, k-NN interpolation
- **SHAP Values**: Shapley value formula from cooperative game theory, TreeSHAP complexity reduction
- **Bayesian Optimization**: Gaussian process priors, Tree-structured Parzen Estimator (TPE), Expected Improvement acquisition
- **Threshold Optimization**: Precision-recall tradeoff, expected value maximization
- **Class Imbalance Metrics**: F-beta score, G-mean, Matthews Correlation Coefficient

### Advanced Methodologies
- **Class Imbalance Handling**: SMOTE oversampling, class weight optimization, threshold tuning
- **Comprehensive Model Comparison**: Logistic Regression, Random Forest, XGBoost, LightGBM
- **Hyperparameter Optimization**: Bayesian optimization with Optuna (TPE sampler), 10-100x faster than GridSearchCV
- **Feature Engineering**: 6 derived features (km_per_driving_day, professional_driver flag, etc.)
- **Model Interpretability**: SHAP summary plots, waterfall plots, dependence plots
- **Threshold Optimization**: Expected value framework for business-driven decision boundary
- **Statistical Validation**: Stratified cross-validation, multiple evaluation metrics
- **Business Translation**: Cost-benefit analysis, ROI estimation, tiered intervention strategy

## 📁 Repository Structure

```
Waze/
├── report.ipynb                            # Main analysis notebook (17 sections, 126 cells)
├── waze_dataset.csv                        # User activity dataset (14,999 users, 13 features)
└── README.md                               # Project documentation
```

The notebook is fully self-contained and will:
1. Load and inspect the Waze user dataset (14,999 users)
2. Assess data quality (handle 700 missing labels, detect outliers)
3. Perform comprehensive EDA with churn pattern analysis
4. Engineer 6 derived features based on domain knowledge
5. Address class imbalance with SMOTE and class weighting
6. Train and evaluate 4 model families with Bayesian hyperparameter optimization (Optuna)
7. Perform SHAP analysis for model interpretability
8. Optimize decision threshold using cost-benefit framework
9. Generate business recommendations with ROI estimates

### Execution Time
- **Full notebook**: ~25-35 minutes (with Optuna Bayesian optimization and SHAP)
  - Bayesian optimization: ~20-25 minutes (RF: 10-15 min, XGBoost: 15-20 min)
  - SHAP analysis: ~5 minutes
- **Without SHAP**: ~20-25 minutes

## 📋 Dataset Description

**Source**: Waze Navigation App User Activity Data

**Size**: 14,999 user records → 14,299 after removing 700 missing labels (4.7%)

**Target Variable**: `label` (binary)
- **Retained** (0): 82.3% (11,763 users)
- **Churned** (1): 17.7% (2,536 users)
- **Class Imbalance**: 5:1 ratio (significant challenge)

**Features** (13 total):

*Usage Intensity:*
- `sessions`: App opens in last month
- `drives`: Driving occurrences (≥1 km) in last month
- `activity_days`: Days app was opened (0-31)
- `driving_days`: Days user drove (0-30)

*Engagement Metrics:*
- `total_sessions`: Estimated total sessions since onboarding
- `n_days_after_onboarding`: Days since user signup (0-3,500)
- `total_navigations_fav1`: Navigations to favorite location 1
- `total_navigations_fav2`: Navigations to favorite location 2

*Driving Behavior:*
- `driven_km_drives`: Total km driven in last month
- `duration_minutes_drives`: Total driving minutes in last month

*Demographics:*
- `device`: Android vs. iPhone (categorical)

*Engineered Features (6 new):*
1. `km_per_driving_day`: Average km per active driving day
2. `percent_sessions_in_last_month`: Recent activity vs lifetime
3. `professional_driver`: Binary flag (drives≥60 AND driving_days≥15)
4. `total_sessions_per_day`: Average sessions per day since onboarding
5. `km_per_hour`: Driving speed indicator
6. `km_per_drive`: Average distance per drive

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **pandas & NumPy**: Data manipulation and numerical computing
- **scikit-learn**: Machine learning algorithms, preprocessing, evaluation metrics
- **XGBoost**: Gradient boosting framework with second-order optimization
- **LightGBM**: Histogram-based gradient boosting (optional)
- **Optuna**: Bayesian hyperparameter optimization with TPE sampler
- **SHAP**: Game-theoretic model interpretability (TreeSHAP)
- **imbalanced-learn**: SMOTE for synthetic oversampling
- **matplotlib & seaborn**: Publication-quality visualizations
- **SciPy**: Statistical computations
- **Jupyter**: Interactive development environment

## 📊 Visualizations

The notebook includes publication-quality visualizations:

### Exploratory Data Analysis
- **Distribution Analysis**: Histograms for all 13 features (churned vs retained)
- **Correlation Heatmap**: Feature relationships with Pearson coefficients
- **Box Plots**: Outlier detection for continuous variables
- **Churn Patterns**: Churn rate by activity_days, driving_days, device type
- **Bivariate Analysis**: Scatter plots (driving_days vs activity_days)

### Model Evaluation
- **Confusion Matrices**: All models with counts and percentages
- **ROC Curves**: All models on same plot with AUC scores
- **Precision-Recall Curves**: Threshold impact on metrics
- **Feature Importance**: XGBoost gain/cover/frequency comparisons
- **Optuna Visualizations**: Hyperparameter importance, optimization history, parallel coordinate plots

### SHAP Analysis (Advanced Interpretability)
- **Summary Plot (Bee Swarm)**: Global feature importance with directional impact
- **Bar Plot**: Aggregated absolute SHAP values
- **Waterfall Plots**: Individual predictions explained (high churn, low churn, uncertain)
- **Dependence Plots**: Top 3 features showing value-SHAP relationships

### Business Impact
- **Expected Value vs Threshold**: Visualize optimal decision boundary
- **Cost-Benefit Comparison**: Model impact on retention economics
- **Tiered Risk Segments**: User distribution by churn probability

## 🎓 Skills Demonstrated

### Data Science
- Exploratory Data Analysis (EDA) with churn pattern identification
- Data quality assessment and anomaly detection
- Feature engineering with domain knowledge
- Class imbalance handling (SMOTE, class weights, threshold tuning)
- Model selection and evaluation across multiple metrics
- Advanced model interpretability (SHAP)
- Business communication and stakeholder reporting

### Machine Learning
- Supervised learning (binary classification)
- Ensemble methods (Random Forest, XGBoost, LightGBM)
- Class imbalance techniques (SMOTE, class weighting)
- Bayesian hyperparameter optimization (Optuna with TPE sampler)
- Threshold optimization for business objectives
- Model interpretability and explainability
- Production deployment considerations

### Mathematics & Statistics
- Loss function optimization (binary cross-entropy)
- Information theory (Gini impurity, entropy)
- Bias-variance tradeoff analysis
- Game theory (Shapley values)
- Bayesian optimization (Gaussian processes, acquisition functions)
- Sampling theory (SMOTE k-NN interpolation)
- Cost-benefit analysis with expected value framework
- Precision-recall tradeoff mathematics

### Business Acumen
- Cost-benefit modeling (campaign cost vs retention value)
- Threshold optimization for maximum ROI
- Tiered intervention strategy design
- Stakeholder communication (executive + technical)
- Financial impact quantification ($1.84M scaled value)

## 🔍 Key Insights

### Critical Findings from EDA

1. **Low Engagement = High Churn**:
   - 0 activity days: 40% churn rate
   - 30 activity days: 0% churn rate
   - Clear negative correlation

2. **High Mileage Churners**:
   - Users driving 200+ km/driving day: Higher churn
   - Suggests professional drivers with alternative apps

3. **Device Agnostic**:
   - iPhone churn: 18.2%
   - Android churn: 17.9%
   - No significant device effect

4. **Professional Drivers**:
   - Distinct behavioral pattern (high drives, high driving days)
   - ~5% of user base
   - Important segment for targeted analysis

5. **Recent Activity Decline**:
   - Churners show lower percent_sessions_in_last_month
   - Indicates disengagement before churn

### Actionable Recommendations

**Tiered Intervention Strategy:**

1. **High Risk (Churn Prob ≥ 70%)**:
   - Personal outreach from customer success team
   - Premium feature trials (e.g., offline maps, carpool)
   - Deep discount offers
   - Survey to understand pain points

2. **Medium Risk (40-70%)**:
   - Automated re-engagement campaigns
   - Push notifications highlighting new features
   - Gamification elements (badges, streaks)
   - Social sharing incentives

3. **Low Risk (<40%)**:
   - Standard engagement (no special intervention)
   - Monitor for risk escalation
   - Maintain product quality

**Segment-Specific Strategies:**

- **Low Engagement Users** (activity_days < 10):
  - Onboarding improvements
  - Tutorial notifications
  - Quick-win features to build habit

- **High-Mileage Churners** (km_per_driving_day > 100):
  - Professional driver program
  - B2B fleet management features
  - Specialized routing for long-haul

- **Declining Users** (percent_sessions_in_last_month < 30%):
  - Win-back campaigns
  - Survey for dissatisfaction reasons
  - Competitive analysis (what are they using instead?)


## 👨‍💻 About the Author

**Roei Asher**
*B.Sc. Mathematics, Hebrew University of Jerusalem*

This project demonstrates my ability to:
- Combine multiple data sources (two notebooks) into cohesive analysis
- Apply advanced techniques (SMOTE, SHAP, Bayesian optimization) to challenging problems
- Implement state-of-the-art hyperparameter tuning (Optuna with TPE)
- Address class imbalance systematically with multiple approaches
- Translate mathematical theory into practical solutions
- Interpret complex models using game-theoretic methods (Shapley values)
- Quantify business impact with cost-benefit analysis
- Communicate effectively to technical and non-technical audiences
- Design production-ready systems with monitoring and retraining
- Balance model performance with business objectives (threshold optimization)
- Acknowledge limitations transparently while proposing solutions
