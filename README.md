# Logistic-Regression-Classification# Task 4: Classification with Logistic Regression

## Objective
Build a binary classification model using Logistic Regression to predict whether a breast tumour is malignant or benign.

## Dataset
**Breast Cancer Wisconsin Dataset**

- Source: Scikit-learn built-in dataset
- Total Records: 569
- Total Features: 30
- Target Classes:
  - 0 – Malignant
  - 1 – Benign

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Implementation Steps

1. Imported the required Python libraries.
2. Loaded the Breast Cancer Wisconsin dataset.
3. Performed data exploration and checked missing values.
4. Split the dataset into training and testing sets (80:20).
5. Standardized the features using StandardScaler.
6. Trained the Logistic Regression model.
7. Evaluated the model using a confusion matrix, precision, recall, F1-score, and ROC-AUC.
8. Plotted the ROC curve.
9. Tuned the classification threshold to 0.4.
10. Visualized and understood the sigmoid function.

## Model Evaluation

- Model: Logistic Regression
- Train-Test Split: 80:20
- Classification Threshold: 0.4
- Test Accuracy: 98%

### Classification Report (Threshold 0.4)

| Metric | Class 0 | Class 1 |
|---|---:|---:|
| Precision | 0.98 | 0.99 |
| Recall | 0.98 | 0.99 |
| F1-Score | 0.98 | 0.99 |

### Confusion Matrix

```text
[[41  1]
 [ 1 71]]
```

## Key Concepts Learned

- Binary Classification
- Logistic Regression
- Feature Standardization
- Confusion Matrix
- Precision and Recall
- ROC Curve and ROC-AUC
- Classification Threshold Tuning
- Sigmoid Function

## Conclusion

Successfully developed a Logistic Regression binary classification model using the Breast Cancer Wisconsin dataset. The model achieved 98% test accuracy with a classification threshold of 0.4, demonstrating excellent classification performance.

This task helped understand binary classification, model evaluation metrics, threshold tuning, and the sigmoid function.
