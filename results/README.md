# Research Results

This folder contains the outputs generated from the exploratory heart disease prediction study.

## Files included

| File | Description |
|---|---|
| `cross_validation_results.csv` | Five-fold stratified cross-validation results |
| `model_accuracy_comparison.png` | Comparison of model accuracy |
| `model_macro_f1_comparison.png` | Comparison of macro F1-scores |
| `logistic_regression_confusion_matrix.png` | Logistic Regression confusion matrix |
| `decision_tree_confusion_matrix.png` | Decision Tree confusion matrix |
| `random_forest_confusion_matrix.png` | Random Forest confusion matrix |
| `svm_confusion_matrix.png` | SVM confusion matrix |

## Key observations

- Logistic Regression achieved the highest accuracy (59.02%) on the initial test set.
- Random Forest achieved the highest mean accuracy (55.8%) during five-fold cross-validation.
- SVM achieved the highest mean macro F1-score (0.331) during cross-validation.
- All models showed difficulty predicting minority classes.

## Important limitation

This is an exploratory academic project using a small public UCI Heart Disease dataset. The results are not clinically validated and should not be used for medical diagnosis.

**Author:** Gouri Shanker Karne
