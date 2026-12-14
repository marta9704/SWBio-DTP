# SWBio-DTP__Individual Project__Breast Cancer

## Project Overview
This project explores the use of statistical analysis and machine learning to distinguish between benign and malignant breast tumours using the Breast Cancer Wisconsin (Diagnostic) Dataset.

The analysis investigates relationships between tumour characteristics and evaluates the performance of k-nearest neighbours (kNN) classification and principal component analysis (PCA).

## Methods
The analysis was performed in Python using Google Colab and includes:

- Descriptive statistics: Exploration of tumour characteristics and their distributions.
- Correlation analysis: Spearman's correlation to identify relationships between variables and reduce redundancy.
- k-Nearest Neighbours (kNN): Classification of benign and malignant tumours, including hyperparameter optimisation and feature scaling.
- Principal Component Analysis (PCA): Dimensionality reduction and evaluation of its effect on classification accuracy.
- Model evaluation: Comparison of classification accuracy and confusion matrices.

## Results
kNN classification using two selected tumour characteristics achieved approximately 95% accuracy.
Classification using the full dataset achieved approximately 94% accuracy.
Five principal components explained approximately 97% of the dataset's variance.
kNN classification using five principal components achieved approximately 94% accuracy.

These findings demonstrate the potential of machine learning to distinguish between benign and malignant tumours.

## How to run
Open the .ipynb notebook in this repository.
Open the notebook using Google Colab.
Run the cells sequentially or select Runtime → Run all.

The notebook requires Python and commonly used data analysis libraries, including:

`pandas`,
`NumPy`,
`matplotlib`,
`seaborn`,
`scikit-learn`,
`kagglehub`

## Dataset
Wolberg, W., Mangasarian, O., Street, N. and Street, W. (1993). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository.

*https://doi.org/10.24432/C5DW2B*
