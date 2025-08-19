# K-means Clustering Analysis: Credit Card Holder Data

## Overview
This repository contains a comprehensive K-means clustering analysis of credit card holder data to develop customer segmentation models.

## Dataset
- **Source**: `credit-card-holder-data.csv`
- **Size**: 8,950 entries with 17 features
- **Features**: Balance, purchases, cash advances, credit limits, payments, tenure, and various frequency metrics

## Key Results

### Optimal Cluster Determination
The analysis used three different metrics to determine the optimal number of clusters:

1. **Distortion Score**: Optimal K = 4 clusters
2. **Calinski-Harabasz Score**: Optimal K = 2 clusters  
3. **Silhouette Score**: Optimal K = 3 clusters

**Final Selection**: K = 3 clusters (average between K=4 and K=2)

### Cluster Characteristics

#### Cluster 0: Low Balance, Low Purchases
- **Size**: 2,995 customers (33.4%)
- **Mean Balance**: $802.36
- **Mean Purchases**: $501.73
- **Profile**: Customers with limited credit card balance who make minimal purchases

#### Cluster 1: Moderate Balance, High Purchases  
- **Size**: 3,001 customers (33.5%)
- **Mean Balance**: $2,198.89
- **Mean Purchases**: $4,229.14
- **Profile**: Active customers with moderate balances who frequently use their cards

#### Cluster 2: High Balance, Low Purchases
- **Size**: 2,954 customers (33.0%)
- **Mean Balance**: $3,990.84
- **Mean Purchases**: $384.76
- **Profile**: High-value customers with substantial balances but infrequent card usage

### Dimensionality Reduction Results

#### Principal Component Analysis (PCA)
- **Top 3 PCs**: Capture 56.3% of total variance
- **Top 2 PCs**: Capture 47.5% of total variance
- **Eigenvalues**: Range from 4.64 (PC1) to 0.00001 (PC17)

#### T-SNE Visualization
- Successfully reduced 17-dimensional data to 2D for cluster visualization
- Clear separation between the three customer segments

### Model Performance
- **Algorithm**: K-means clustering with standardized features
- **Preprocessing**: StandardScaler applied to all numerical features
- **Convergence**: Model successfully converged for all tested K values

## Business Insights
The clustering reveals three distinct customer segments that can inform targeted marketing strategies:
1. **Conservative users** (Cluster 0): Focus on increasing engagement
2. **Active users** (Cluster 1): Maintain relationship, cross-selling opportunities  
3. **Premium users** (Cluster 2): High-value retention strategies

## Files
- `main.ipynb`: Complete analysis notebook
- `credit-card-holder-data.csv`: Raw dataset
- `model.sav`: Trained K-means model (pickle format)
