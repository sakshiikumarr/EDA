# 📊 Bank Marketing Analysis & Classification

An end-to-end data analysis and machine learning project based on the **Bank Marketing dataset**, exploring customer characteristics, campaign-related factors, patterns in subscription behavior, and predictive modeling.

The project progresses from **exploratory data analysis (EDA)** to **clustering, dimensionality reduction, and classification**.

---

## 🎯 Project Overview

The objective of this project is to explore the factors associated with whether a bank customer subscribes to a term deposit (`y`) and to build a machine learning model for predicting the target outcome.

The analysis is organized into three stages:

```text
Data Exploration
      ↓
Advanced EDA & Clustering
      ↓
PCA & Random Forest Classification
```

---

## 📁 Dataset

The project uses the **Bank Marketing dataset (`bank-full.csv`)**.

The dataset contains information about:

- Customer demographics
- Previous marketing campaign interactions
- Contact information
- Economic indicators
- Campaign details
- Whether the customer subscribed to a term deposit

The target variable is:

```text
y
```

with the classes:

- `yes` — customer subscribed
- `no` — customer did not subscribe

---

# 🔎 Part 1 — Exploratory Data Analysis

**Notebook:** `01_data_cleaning_and_exploratory_analysis.ipynb`

The first stage focuses on understanding the structure and characteristics of the dataset.

### Analysis Performed

#### Dataset Overview
- Dataset dimensions
- Preview of records
- Summary statistics
- Data type inspection
- Missing-value analysis

#### Data Cleaning
Categorical variables are cleaned by:
- Removing leading/trailing whitespace
- Converting values to lowercase

#### Univariate Analysis

The distribution of individual variables is explored using:

- Histograms
- Count plots
- Target-variable distribution

#### Bivariate Analysis

Relationships between variables and the target are investigated using:

- Categorical vs. target count plots
- Numerical vs. target box plots

#### Multivariate Analysis

The notebook also explores relationships between multiple variables using:

- Correlation heatmap
- Pair plots
- Stacked percentage plots

---

# 📈 Part 2 — Advanced EDA & Clustering

**Notebook:** `02_advanced_eda_and_clustering.ipynb`

The second stage extends the exploratory analysis with deeper statistical analysis and unsupervised learning.

### Statistical Analysis

The analysis includes:

- Descriptive statistics
- Skewness
- Quantile analysis
- Frequency distributions

### Distribution Analysis

Numerical and categorical variables are visualized using:

- Histograms with KDE
- Count plots
- Box plots

### Two-Dimensional Analysis

Relationships between variables are explored through:

- Numerical vs. numerical pair plots
- Numerical vs. categorical box plots
- Categorical vs. categorical cross-tabulations

### Correlation Analysis

A correlation heatmap is used to examine relationships among numerical features.

### K-Means Clustering

K-Means clustering is applied to identify groups of similar observations.

The clustering workflow includes:

```text
Categorical Encoding
        ↓
Feature Scaling
        ↓
K-Means Clustering
        ↓
Cluster Assignment
        ↓
Cluster Visualization
```

The analysis uses **3 clusters** with `random_state=42`.

---

# 🤖 Part 3 — PCA & Random Forest Classification

**Notebook:** `03_pca_and_random_forest_classification.ipynb`

The final stage moves from exploratory analysis to supervised machine learning.

### Data Preprocessing

The features are divided into numerical and categorical variables.

The preprocessing pipeline applies:

- `StandardScaler` to numerical features
- `OneHotEncoder` to categorical features
- Handling of unseen categorical values

### Train-Test Split

The dataset is divided into training and testing sets using an **80/20 split** with stratification.

### Principal Component Analysis

PCA is applied for dimensionality reduction after preprocessing.

The analysis examines the explained variance of the principal components to understand how much information is retained.

### Random Forest Classification

A **Random Forest Classifier** is trained using:

```text
Number of Trees: 200
Random State: 42
```

The complete machine learning pipeline is:

```text
Raw Dataset
     ↓
Feature Selection
     ↓
Train / Test Split
     ↓
Scaling + One-Hot Encoding
     ↓
PCA
     ↓
Random Forest
     ↓
Predictions
```

---

## 📊 Model Evaluation

The Random Forest model is evaluated using multiple metrics.

### Accuracy

Measures the overall proportion of correctly classified observations.

### Classification Report

Provides:

- Precision
- Recall
- F1-score
- Support

for each target class.

### Confusion Matrix

A confusion matrix is visualized using a heatmap to examine correct and incorrect predictions across the two classes.

### ROC-AUC

The model's probability predictions are used to calculate the **ROC-AUC score**.

A ROC curve is also plotted to visualize the model's ability to distinguish between the two classes.

### Cross-Validation

The model is additionally evaluated using **5-fold Stratified Cross-Validation** to provide a more robust estimate of model performance.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Data analysis and machine learning |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| Scikit-learn | Preprocessing, clustering, PCA and machine learning |
| Jupyter Notebook | Interactive analysis |

---

## 👩‍💻 Project

This project was developed as part of an exploratory data analysis and machine learning study using the Bank Marketing dataset.

It demonstrates the progression from **data understanding and visualization to unsupervised learning, dimensionality reduction, and supervised classification**.
