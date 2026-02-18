# Classifying and Clustering Red Wines: A Machine Learning Approach

This project explores how well red wine quality can be predicted using machine learning and whether wines naturally form meaningful groups based on their chemical properties.

We apply both supervised and unsupervised learning methods to the Red Wine Quality dataset, comparing different models and analyzing how features like alcohol, acidity, sulphates, and citric acid relate to wine quality.

## What this project does

- Cleans and explores the red wine quality dataset  
- Trains and compares multiple classifiers:
  - KNN  
  - Logistic Regression  
  - Random Forest  
  - Support Vector Machine (SVM)  
- Evaluates models with and without PCA  
- Performs clustering using:
  - K-Means  
  - Hierarchical clustering  
- Visualizes results using PCA, confusion matrices, ROC curves, and cluster plots  
- Analyzes how chemical features relate to wine quality  

## Dataset

Red Wine Quality dataset from the :contentReference[oaicite:0]{index=0}.

## Tools & Methods

- Python  
- NumPy, pandas, scikit-learn  
- Matplotlib, seaborn  
- PCA  
- K-Means clustering  

## How to run

1. Install dependencies  
2. Open the main notebook  
3. Run the cells in order to reproduce results and plots  

## Results

- Random Forest performed best for classification  
- PCA helped with visualization but slightly reduced accuracy for some models  
- Clustering revealed meaningful groups related to wine chemistry, with partial alignment to quality  

## Authors

Haniah Khan  
Zenab Basit  
