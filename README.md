# Medical Data Scaling Techniques: A Comparative Study

## Project Overview
This research investigates the impact of 12 different feature scaling techniques on the performance of three machine learning classification algorithms across three medical datasets.

The main objective is to evaluate how different scaling methods influence classification performance and identify the most effective techniques for each dataset and model.

## Datasets
- Heart Failure Prediction Dataset
- Chronic Kidney Disease Dataset
- Indian Liver Patient Dataset

## Machine Learning Models
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Random Forest (RF)

## Feature Scaling Techniques
The study evaluates 12 preprocessing configurations, including:
- No Scaling (Baseline)
- Min-Max Scaling [0, 1]
- Min-Max Scaling [-1, 1]
- Equilibration
- Geometric Mean
- Arithmetic Mean
- de Buchet (p = 1)
- de Buchet (p = 2)
- IBM MPSX
- Lp-Norm (p = 1)
- Lp-Norm (p = 2)
- Z-Score Standardization

## Experimental Setup
- 3 medical datasets
- 3 machine learning models
- 12 scaling configurations
- Stratified 10-Fold Cross-Validation
- Hyperparameter tuning using GridSearchCV

## Evaluation Metrics
- Accuracy
- Macro F1-Score
- Mean and Standard Deviation

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Status
Research implementation and experimental results.
