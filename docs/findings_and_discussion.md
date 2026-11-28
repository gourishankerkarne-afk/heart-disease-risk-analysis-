# Research Findings and Discussion

## 1. Overview

Four machine learning classification algorithms were evaluated using the UCI Heart Disease dataset.

## 2. Test-Set Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 59.02% | 0.395 |
| Decision Tree | 42.62% | 0.303 |
| Random Forest | 55.74% | 0.286 |
| SVM | 49.18% | 0.238 |

Logistic Regression achieved the highest accuracy and macro F1-score on the initial test set.

## 3. Cross-Validation Results

Five-fold stratified cross-validation produced the following mean scores:

| Model | Mean Accuracy | Mean Macro F1 |
|---|---:|---:|
| Logistic Regression | 52.1% | 0.309 |
| Decision Tree | 33.9% | 0.246 |
| Random Forest | 55.8% | 0.285 |
| SVM | 52.4% | 0.331 |

Random Forest achieved the highest mean accuracy, while SVM achieved the highest mean macro F1-score.

## 4. Key Findings

1. Model performance differed depending on the evaluation metric.
2. Logistic Regression performed best on the initial test set.
3. Random Forest achieved the highest average accuracy in cross-validation.
4. SVM achieved the highest average macro F1-score in cross-validation.
5. All models experienced difficulty classifying minority target categories.
6. The small and imbalanced dataset limits the reliability and generalizability of the results.

## 5. Discussion

The results demonstrate that machine learning algorithms can be explored for classification using publicly available heart disease data. However, no single algorithm performed best across all evaluation measures.

The difference between test-set and cross-validation performance also highlights the importance of evaluating models across multiple data splits.

The poor performance for some minority classes suggests that further research should investigate class imbalance, additional data, feature selection and alternative modelling approaches.

## 6. Conclusion

This exploratory study provided practical experience in data preprocessing, machine learning classification, model evaluation and cross-validation.

The findings should be interpreted cautiously because of the dataset's limited size and class imbalance. Further research using larger and more representative healthcare datasets is required before drawing conclusions about clinical applicability.

**Author:** Gouri Shanker Karne
