# Bank Personal Loan — Customer Segmentation

Unsupervised machine learning project that segments bank customers into meaningful groups using KMeans and Agglomerative Hierarchical Clustering, both with and without PCA dimensionality reduction.

## Project Overview

Banks hold rich customer data but struggle to act on it at scale. This project applies clustering algorithms to discover natural customer segments — groups that share similar financial behavior, demographics, and product usage — without any predefined labels.
Understanding these segments helps banks personalize loan offers, reduce churn, and allocate marketing spend more effectively.
## Methodology

### 1. Data Preprocessing

Dropped irrelevant columns (ID, ZIP Code)
Encoded categorical variables
Checked for null values
Detected and capped outliers using the IQR method (Tukey fences: Q1 − 1.5×IQR, Q3 + 1.5×IQR)
Scaled all features using StandardScaler before clustering

### 2. Exploratory Data Analysis

Boxplots for continuous features (before and after outlier treatment)
Scatter plot of Income vs CCAvg as a visual anchor
Spearman correlation matrix

### 3. Dimensionality Reduction — PCA

Fitted PCA on scaled data
Selected 7 components based on cumulative explained variance plot
Used PCA-reduced data as an alternative input for both clustering models

### 4. KMeans Clustering

Iterated k from 1 to 7
Evaluated using WCSS (Elbow Method) and Silhouette Score
Used KneeLocator to automatically detect the optimal elbow point
Applied on both raw scaled data and PCA components

### 5. Agglomerative Hierarchical Clustering

Visualized cluster hierarchy using Dendrograms (Ward linkage)
Determined optimal cluster count by reading the dendrogram cutoff
Applied on both raw scaled data and PCA components

## Results & Segment Analysis

Each model output was analyzed using a segment profile table showing the mean feature values and data proportion per cluster. Key dimensions examined per segment:

  - Average Income and CCAvg (spending behavior)
  - Education level and Family size
  - Product adoption (Securities, CD Account, Online, CreditCard)
  - Personal Loan uptake rate
