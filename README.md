# Human Activity Recognition - K-Means Clustering (Milestone 3)

## Overview
This project applies unsupervised learning to discover distinct human activity patterns from smartphone sensor data without using pre-existing labels. We use K-Means clustering alongside advanced techniques to group complex accelerometer and gyroscope readings into meaningful motion categories.

## What We Did

### 1. Data Preparation
- **Dataset**: 7,352 sensor readings with 561 features from 30 individuals
- **Scaling**: Applied StandardScaler to normalize features (acceleration and rotation have different units)
- **Redundancy Removal**: Dropped 308 highly correlated features (>0.95 correlation), reducing to 253 unique features

### 2. Cluster Optimization
- **Elbow Method**: Identified optimal k by plotting inertia decay
- **Silhouette Analysis**: Validated cluster quality with silhouette scores
- **Chosen k=4**: Balances granular motion patterns (sitting, standing, walking, running) with cluster separation

### 3. Analysis & Visualization
- **Cluster Centers**: Analyzed feature magnitudes to identify Static vs Dynamic activity groups
- **PCA Projection**: Visualized 4 visually distinct, well-separated clusters in 2D space
- **Anomaly Detection**: Identified 5% of data points farthest from cluster centers (likely transitions or individual variation)

### 4. Algorithm Comparison
Tested 4 clustering methods and compared silhouette scores:

| Algorithm | Silhouette Score |
|-----------|------------------|
| GMM | 0.132 ⭐ |
| K-Means | 0.114 |
| Agglomerative | 0.086 |
| BIRCH | 0.086 |

**Winner**: Gaussian Mixture Model (GMM) best captures overlapping motion patterns as probability distributions rather than hard boundaries.

## Key Findings
- ✅ Scaling was **critical** - without it, K-Means would overweight larger sensor values
- ✅ 4 clusters naturally emerge from the data, representing distinct motion intensities
- ✅ GMM outperforms K-Means, suggesting human activities exist on spectrums, not strict categories
- ✅ 5% of outliers are legitimate (individual variation, activity transitions), not just noise

## Project Structure
```
har-kmeans-clustering/
├── har_clustering_milestone3.ipynb    # Complete analysis notebook
├── human_activity_master.csv           # Dataset (7,352 × 561)
├── Project 3.pdf                       # Original requirements
└── README.md                           # This file
```

## How to Run
1. Install dependencies: `pip install pandas scikit-learn numpy matplotlib seaborn`
2. Open `har_clustering_milestone3.ipynb` in Jupyter
3. Run cells top-to-bottom to see analysis, plots, and insights
4. Review markdown cells for detailed interpretations after each major step

## Technologies
- Python 3.13
- pandas, scikit-learn, numpy
- matplotlib, seaborn (visualization)
- K-Means, Hierarchical Clustering, GMM, BIRCH

---
**Author**: Ahmed Elsafty | **Date**: May 2026
