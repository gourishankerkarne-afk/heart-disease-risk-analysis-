# Research Methodology

## 1. Research Design

This study follows a quantitative, exploratory predictive analytics approach to examine the application of machine learning algorithms to heart disease data.

## 2. Dataset Description

The study uses the publicly available UCI Heart Disease dataset.

- Source: UCI Machine Learning Repository
- Dataset size: 303 observations
- Features: 13 input variables
- Target variable: `num`
- Target classes: 0, 1, 2, 3 and 4

The target represents the presence and severity categories in the original dataset.

## 3. Data Preprocessing

The following preprocessing procedures were applied:

- Identified missing values.
- Used median imputation for numerical variables.
- Used most-frequent imputation for categorical variables.
- Applied StandardScaler to numerical variables.
- Applied one-hot encoding to categorical variables.

Preprocessing was implemented using Scikit-learn pipelines.

## 4. Train-Test Split

The dataset was divided into:

- 80% training data
- 20% testing data

Stratified sampling was used to preserve the target-class distribution. A random state of 42 was used for reproducibility.

## 5. Machine Learning Algorithms

Four classification algorithms were evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)

## 6. Model Evaluation

The following evaluation metrics were used:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Weighted F1-score
- Confusion matrix

Five-fold stratified cross-validation was also conducted to examine model performance across multiple training and validation splits.

## 7. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- UCI Machine Learning Repository
- Power BI

## 8. Research Limitations

- The dataset contains only 303 observations.
- The target classes are imbalanced.
- The dataset is not a longitudinal inpatient Electronic Health Record (EHR) dataset.
- The models have not undergone external or clinical validation.
- Performance estimates may vary because of the small dataset and limited minority-class observations.

## 9. Ethical Considerations

This study uses publicly available data for academic and exploratory analysis. The models are not intended for clinical diagnosis or treatment decisions.

**Author:** Gouri Shanker Karne
