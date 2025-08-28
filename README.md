# Fraud Detection with Machine Learning

This project benchmarks multiple classification algorithms to detect fraudulent financial transactions.

## Overview
- **Problem**: Fraudulent transactions are rare and hard to detect due to class imbalance.  
- **Approach**: Applied preprocessing (balancing, normalization) and trained several ML models.  
- **Evaluation**: Compared models using accuracy, precision, recall, and F1-score.  

## Dataset
Dataset: [Credit Card Fraud Detection (Kaggle)](https://www.kaggle.com/code/gpreda/credit-card-fraud-detection-predictive-models)  
- 284,807 transactions, with 492 fraud cases (highly imbalanced).  
- 31 columns: 28 anonymized (PCA), plus *Time*, *Amount*, and *Class* (0 = non-fraud, 1 = fraud).  

## Algorithms Implemented
- **Decision Tree Classifier**  
- **Random Forest**  
- **Naive Bayes**  
- **Gradient Boosting Classifier**  
- **Support Vector Machine (SVM)**  
- **Shallow Neural Network**

## How to Run
```bash
git clone https://github.com/Youssef1238/fraud-detection-ml.git
cd ml-fraud
pip install -r requirements.txt
jupyter notebook
```

## Contributors
- AIT M'HIND OUYHIA YOUSSEF 
- [AMRANI ZAKARIA](https://github.com/ZakariaeAmrani1)  
- [Brijja Naime](link)


