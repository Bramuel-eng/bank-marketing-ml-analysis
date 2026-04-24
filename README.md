# Bank Marketing Campaign - Logistic Regression & KNN

**Student:** Bramuel Bukhuni  
**Course:** SIT720 Machine Learning  
**Institution:** Deakin University

## Project Overview

Predicting whether a client will subscribe to a term deposit based on direct marketing campaigns of a Portuguese banking institution.

## Dataset

- **Source:** Bank Marketing Dataset
- **Samples:** 41,188 clients
- **Features:** 20 input variables (age, job, marital status, education, etc.)
- **Target:** Binary classification (yes/no subscription)
- **Class Distribution:** Imbalanced (88.73% no, 11.27% yes)

## Assignment Tasks

### Question 1: Baseline Logistic Regression
- Built baseline model with standard evaluation metrics
- Metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC

### Question 2: Hyperparameter Tuning
- Grid Search with 5-fold cross-validation
- Optimized regularization parameter C
- Performance comparison with baseline

### Question 3: Regularized Models
- L1 Regularization (Lasso) - feature selection
- L2 Regularization (Ridge) - weight shrinkage

### Question 4: Model Comparison
- Compared baseline, L1, and L2 models
- Evaluated trade-offs between regularization methods

### Question 5: Threshold Tuning
- Tested thresholds: [0.2, 0.3, 0.4, 0.6, 0.7, 0.8]
- Optimized decision boundary for business objectives

### Question 6: K-Nearest Neighbors
- Implemented KNN with K tuning (K=1 to 20)
- Optimal K selection via cross-validation
- Comparison with Logistic Regression:
  - Number of parameters
  - Training time
  - Prediction time
  - Model performance

### Question 7: Client Analysis
- Feature importance analysis
- Demographic segmentation (age, job, education, marital status)
- Identified high-likelihood customer segments for targeted marketing

## Key Findings

- **Best Threshold:** 0.2 (maximizes F1-score)
- **Optimal KNN K:** 3
- Logistic Regression outperforms KNN in both speed and performance
- Feature analysis reveals key customer characteristics for successful campaigns

## Technologies Used

- Python 3.8+
- pandas, NumPy
- scikit-learn (LogisticRegression, KNeighborsClassifier)
- matplotlib, seaborn (visualization)

## Files

- `Bank_Marketing_LR_KNN_Week6_Clean.ipynb` - Main assignment notebook
- `Bank_Marketing_Data_Explorer.ipynb` - Initial data exploration
- `README.md` - This file

*Note: CSV datasets excluded from repository due to size*
