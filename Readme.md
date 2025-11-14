# 🛡️ Network Intrusion Detection System (NIDS) using Machine Learning

This project implements machine learning algorithms for **Network
Intrusion Detection**, following the approach described in the research
paper **"Machine Learning in Network Intrusion Detection"**.

It uses the **KDD Cup 1999 dataset** to classify network traffic into:

-   **Normal**
-   **DoS**
-   **Probe**
-   **U2R**
-   **R2L**

using both **Single-Stage** and **Multi-Stage** classification
techniques.

## 📌 Project Overview

The goal of this project is to evaluate how different ML models perform
in detecting network anomalies by replicating the methodology from the
research paper.

### 🔍 Key Features

-   **Dataset Ingestion**
    -   Automatically downloads and loads the KDD Cup '99 (10% subset).
-   **Preprocessing**
    -   Logarithmic scaling (`log10`) for highly skewed features.
    -   Min-Max normalization (scaled to **\[0, 10\]**).
    -   Encoding categorical features (`protocol_type`, `service`,
        `flag`).
-   **Feature Reduction**
    -   Correlation matrix generation (similar to the paper's Figure 3).
    -   PCA reducing **41 → 30 features**.
-   **Models Implemented**
    -   **Gaussian Naive Bayes**
    -   **Decision Tree** (C4.5 style, max depth = 9)
    -   **Random Forest** (11 estimators)
    -   **K-Means Clustering** (unsupervised)
-   **Evaluation Metrics**
    -   False Positive Rate (FPR)
    -   Precision
    -   Recall (True Positive Rate)

## 📂 Dataset

-   **Name:** KDD Cup 1999 (10% subset)\
-   **Samples:** \~494,021\
-   **Features:** 41 + label\
-   **Source:** UCI Machine Learning Repository

### 🔐 Attack Category Mapping

  Label   Category
  ------- ----------
  0       Normal
  1       Probe
  2       DoS
  3       U2R
  4       R2L

## 🛠️ Installation & Requirements

### 1. Clone the Repository

``` bash
git clone <your-repo-url>
cd nids-kdd99
```

### 2. Install Dependencies

``` bash
pip install -r requirements.txt
```

Or manually install:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 🚀 How to Use

Run the Jupyter Notebook:

``` bash
jupyter notebook NIDS_Implementation.ipynb
```

The notebook will:

1.  Download & load the KDD dataset\
2.  Preprocess and scale the features\
3.  Perform PCA\
4.  Train all four models\
5.  Compare model performance

## 📊 Methodology & Results

### 1. Feature Correlation

A correlation heatmap is generated to identify redundant and highly
related features.

### 2. PCA (Principal Component Analysis)

Dimensionality reduced from **41 to 30 principal components**.

### 3. Model Performance Comparison

  Model           Recall (TPR)   Precision   Notes
  --------------- -------------- ----------- -----------------------
  Naive Bayes     \~94%          Moderate    High FPR
  Decision Tree   \~98%          High        Good generalization
  Random Forest   \~99%          Highest     Best overall
  K-Means         \~92%          Moderate    Unsupervised approach

A bar chart comparing Recall and Precision is generated within the
notebook.

## 📁 Project Structure

    .
    ├── NIDS_Implementation.ipynb   # Main Jupyter Notebook
    ├── README.md                   # Documentation (this file)
    └── requirements.txt            # Dependency list

## 📜 References

-   **KDD Cup 1999 Dataset** -- Third International Knowledge Discovery
    and Data Mining Tools Competition\
-   **Research Paper:** *Machine Learning in Network Intrusion
    Detection*\
    by Liru Long, Xilei Wang, Xiaoxi Zhu.

## 🤝 Contributing

Contributions are welcome!

Possible improvements: - Implement Cascaded Classifier (Decision Tree +
GMM) - Apply Class-Specific Feature Reduction - Test on newer datasets
(NSL-KDD, UNSW-NB15)
