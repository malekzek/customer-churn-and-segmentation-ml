# Customer Churn Prediction and Segmentation

**Author:** Malek Zaknoun  

## Project Overview
This project presents an end-to-end machine learning pipeline for predicting customer churn and segmenting customers in the telecommunications domain.

Supervised learning models were used to predict churn, while unsupervised learning techniques were applied to identify meaningful customer segments.

## Dataset
- Telecom customer dataset
- 7,043 customer records
- Demographic, behavioral, and financial features
- Target variable: Churn Label

## Methods Used
### Supervised Learning
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

### Unsupervised Learning
- K-Means Clustering
- PCA for visualization

## Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

Recall was emphasized due to the business cost of missing churners.

## Results
- Random Forest achieved the best overall performance
- Three meaningful customer segments were identified:
  - High-Risk At-Risk Customers
  - Loyal Low-Cost Customers
  - High-Value Premium Customers

## Key Figures
### 1) Churn Distribution
![Churn Distribution](ml%20project/figures/churn_distribution.png)

### 2) Model Accuracy Comparison
![Accuracy Comparison](ml%20project/figures/accuracy_comparison.png)

### 3) Model Recall Comparison
![Recall Comparison](ml%20project/figures/recall_comparison.png)

### 4) Best Model Confusion Matrix (Random Forest)
![Random Forest Confusion Matrix](ml%20project/figures/confusion_matrix_rf.png)

### 5) Customer Segmentation (K-Means)
![K-Means Clustering](ml%20project/figures/k-means.png)

## Files
- `notebook.ipynb` – main analysis
- `figures/` – all visualizations
- `report.pdf` – final written report
- `presentation.pptx` – final presentation

## Conclusion
Combining churn prediction with customer segmentation provides actionable insights for targeted retention strategies.
