# Palmer Penguins Clustering Analysis

> Detailed unsupervised learning analysis comparing 5 clustering algorithms to discover natural groupings in Antarctic penguin morphological data

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🎯 Project Overview

This project demonstrates **unsupervised learning techniques** by implementing and comparing **5 clustering algorithms** on the Palmer Penguins dataset. Through rigorous mathematical analysis, algorithm comparison, and data-driven selection methodology, I identified **6 optimal clusters** that successfully differentiate penguin populations by species and biological sex, revealing sexual dimorphism patterns across three Antarctic penguin species.

**Key Achievement:** Comprehensive comparison of K-means, Hierarchical, Spectral, DBSCAN, and Gaussian Mixture Models with detailed tradeoff analysis, validating results against ecological research (Gorman et al., 2014) and achieving 94% cluster-species agreement.

## 📊 Project Impact

### Research Value
- **Automated Classification**: Enable rapid species/sex identification from morphological measurements
- **Pattern Discovery**: Uncovered natural groupings aligned with biological theory without supervision
- **Conservation Support**: Reproducible framework for monitoring penguin populations
- **Scientific Validation**: Results confirm ecological sexual dimorphism documented in peer-reviewed research

### Technical Metrics
| Metric | Value | Interpretation |
|--------|-------|----------------|
| **Optimal Clusters** | 6 | 3 species × 2 sexes |
| **Silhouette Score** | 0.550 | Good cluster separation |
| **Inertia (WCSS)** | 1,284.7 | Converged solution |
| **PCA Variance** | 88.2% | First 2 components capture majority |
| **Cluster-Species Agreement** | 94% | High biological validity |

## 🔬 Technical Highlights

### Mathematical Rigor
Every clustering problem requires understanding the theoretical foundations. This analysis demonstrates deep knowledge of:

- **K-means Objective Function**: WCSS minimization with Lloyd's algorithm convergence proof
- **Hierarchical Clustering**: Ward linkage criterion and dendrogram analysis
- **Spectral Clustering**: Graph Laplacian eigendecomposition and kernel methods
- **DBSCAN**: Density-based connectivity with epsilon-neighborhood theory
- **Gaussian Mixture Models**: EM algorithm with probabilistic cluster assignment
- **Cluster Validation**: Silhouette score, inertia, BIC/AIC formulas with mathematical derivations
- **Dimensionality Reduction**: PCA eigendecomposition and variance explanation
- **Statistical Testing**: ANOVA tests for feature differences across species (F-statistics, p-values)

### Methodologies
- **Optimal K Selection**: Combined elbow method and silhouette analysis (k=2 to k=10)
- **Algorithm Selection Framework**: 6 criteria × 8 scenarios decision matrix
- **Feature Engineering**: StandardScaler normalization, one-hot encoding
- **Model Validation**: Silhouette scores, timing benchmarks, biological validation
- **Hyperparameter Tuning**: K-distance plots (DBSCAN), covariance types (GMM)
- **Dimensionality Reduction**: PCA for visualization and variance analysis
- **Statistical Analysis**: ANOVA tests, correlation analysis, descriptive statistics

### Advanced Techniques
- **Five Clustering Algorithms**: K-means, Hierarchical (Ward), Spectral (graph Laplacian), DBSCAN (density-based), GMM (probabilistic)
- **Algorithm Tradeoff Analysis**: Detailed advantages/disadvantages for each method
- **Cluster Evaluation**: Inertia, silhouette, BIC/AIC, dendrogram, k-distance plots
- **Noise Detection**: DBSCAN outlier identification with epsilon tuning
- **Soft Clustering**: GMM probabilistic assignments with covariance structure comparison
- **PCA Visualization**: 2D projection capturing 88% variance for all algorithms
- **Biological Validation**: Cross-referencing clusters with known species/sex labels
- **Performance Benchmarking**: Computational timing and efficiency comparison
- **Decision Framework**: Data-driven algorithm selection with scenario-based recommendations
- **Professional Reporting**: Both executive summary and technical report for stakeholders

## 📁 Repository Structure

```
Penguins/
├── report.ipynb                    # Main analysis notebook
├── penguins.csv                    # Palmer Penguins dataset (344 samples, 7 features)
└── README.md                       # Project documentation
```

## 🚀 Quick Start

The notebook is fully self-contained and will:
1. Load and explore the Palmer Penguins dataset
2. Perform statistical EDA with correlation and ANOVA tests
3. Apply optimal k selection using elbow and silhouette methods
4. Implement and compare 5 clustering algorithms:
   - K-means (baseline)
   - Hierarchical with Ward linkage
   - Spectral with graph Laplacian
   - DBSCAN with density-based detection
   - Gaussian Mixture Models with EM
5. Analyze algorithm tradeoffs and selection criteria
6. Benchmark performance (silhouette scores, timing)
7. Visualize all algorithms in PCA-reduced 2D space
8. Provide data-driven algorithm recommendation with justification
9. Provide biological interpretation aligned with species/sex
10. Generate executive and technical stakeholder reports

## 📋 Dataset Description

**Source**: [Palmer Penguins Dataset](https://allisonhorst.github.io/palmerpenguins/) (Gorman et al., 2014)

**Size**: 344 penguin observations (after removing 0.9% missing values)

**Features** (7 total):
- **Species**: Adelie, Chinstrap, Gentoo (3 species)
- **Island**: Biscoe, Dream, Torgersen (3 islands in Palmer Archipelago)
- **Morphological Measurements**:
  - Bill length (mm)
  - Bill depth (mm)
  - Flipper length (mm)
  - Body mass (g)
- **Biological Sex**: Male, Female

**Cluster Target**: Unsupervised discovery of natural groupings (k=6 optimal)

**Species Distribution**:
- Adelie: 146 penguins (42.4%)
- Gentoo: 123 penguins (35.8%)
- Chinstrap: 68 penguins (19.8%)

## 🛠️ Technologies Used

- **Python 3.8+**: Core programming language
- **pandas & NumPy**: Data manipulation and numerical computing
- **scikit-learn**: 5 clustering algorithms (K-means, Hierarchical, Spectral, DBSCAN, GMM), PCA, StandardScaler, metrics
- **matplotlib & seaborn**: Statistical visualization and plotting
- **SciPy**: Hierarchical linkage, dendrogram, statistical tests, eigendecomposition
- **Jupyter**: Interactive development environment

## 📊 Visualizations

The notebook includes publication-quality visualizations:
- **Elbow Plot**: Inertia vs. number of clusters (k=2 to k=10)
- **Silhouette Analysis**: Cluster quality metrics across different k values
- **Correlation Heatmap**: Pearson coefficients for morphological features
- **Distribution Plots**: Feature distributions by species with KDE overlays
- **PCA Scatter Plots**: All 5 algorithms visualized in 2D principal component space
- **Dendrogram**: Hierarchical clustering tree structure with Ward linkage
- **K-Distance Plot**: DBSCAN epsilon selection visualization
- **Algorithm Comparison**: Side-by-side performance metrics (silhouette, timing)
- **Cluster Composition**: Grouped bar charts showing species/sex distribution per cluster

## 🎓 Skills Demonstrated

### Data Science
- Exploratory Data Analysis (EDA) with statistical rigor
- Missing value handling and data cleaning
- Feature scaling and preprocessing
- Model selection and hyperparameter tuning
- Cluster validation with multiple metrics
- Dimensionality reduction for visualization

### Machine Learning
- Unsupervised learning (5 clustering algorithms)
- K-means, Hierarchical, Spectral, DBSCAN, Gaussian Mixture Models
- Algorithm tradeoff analysis and selection methodology
- Optimal k selection using elbow method and silhouette scores
- Hyperparameter tuning (epsilon, covariance types)
- Principal Component Analysis (PCA)
- Model comparison and benchmarking
- Performance evaluation with multiple metrics

### Mathematics & Statistics
- Optimization theory (minimizing objective functions)
- Linear algebra (eigendecomposition, PCA)
- Distance metrics (Euclidean norm)
- Statistical testing (ANOVA, F-statistics, p-values)
- Convergence analysis (Lloyd's algorithm)
- Probability and distributions

### Business Communication
- Executive summaries for non-technical stakeholders
- Technical reports for data science teams
- Clear visualization for decision-making
- Actionable recommendations and impact analysis

## 👨‍💻 About the Author

**Roei Asher**
*B.Sc. Mathematics, Hebrew University of Jerusalem*

This project demonstrates my ability to:
- Apply rigorous mathematical theory to real-world data science problems
- Implement and compare 5 different clustering algorithms with detailed tradeoff analysis
- Build data-driven algorithm selection frameworks for diverse scenarios
- Validate models using statistical methods and domain knowledge
- Balance computational efficiency with modeling flexibility
- Communicate complex technical findings to diverse audiences
- Translate unsupervised learning results into actionable insights

## 📚 References

Gorman, K. B., Williams, T. D., & Fraser, W. R. (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus *Pygoscelis*). *PLOS ONE*, 9(3), e90081. https://doi.org/10.1371/journal.pone.0090081
---

**Note**: This project uses real ecological data and validates computational findings against peer-reviewed scientific research, demonstrating the intersection of data science and biological sciences.
