# Customer Segmentation and Sales Analysis Using Real-World Online Retail Data

## Research Question

Can Recency, Frequency, and Monetary (RFM) features derived from historical customer transactions predict whether a customer will make another purchase within the next two months?

## Project Overview

This project uses machine learning to predict customer repurchase behavior using real-world online retail transaction data from the UCI Machine Learning Repository.

The project applies the RFM (Recency, Frequency, and Monetary) framework to construct customer-level features and uses supervised machine learning classification models to predict future purchasing behavior.

The analysis includes data cleaning, exploratory data analysis, feature construction, model training, model comparison, hyperparameter tuning, validation, and final test evaluation.

The goal is to explore whether historical customer purchasing behavior can provide useful information for predicting future purchases.

## Dataset

### Source

The dataset used in this project is the **Online Retail Dataset** from the UCI Machine Learning Repository.

- **Dataset:** Online Retail
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 352
- **Link:** https://archive.ics.uci.edu/dataset/352/online+retail
- **DOI:** https://doi.org/10.24432/C5BW33

### How to Obtain the Dataset

1. Visit the [UCI Online Retail dataset page](https://archive.ics.uci.edu/dataset/352/online+retail).
2. Download the dataset.
3. Extract the downloaded files if necessary.
4. Locate the Excel file named `Online Retail.xlsx`.
5. Place `Online Retail.xlsx` in the same directory as the Jupyter Notebook.

The dataset is not included in this repository. Users must download it directly from UCI.

## Features and Target Variable

### RFM Features

The model uses three customer-level features:

| Feature | Description |
|---|---|
| Recency | Number of days since the customer's most recent purchase during the observation period. |
| Frequency | Number of distinct invoices associated with the customer during the observation period. |
| Monetary | Total sales value associated with the customer during the observation period. |

### Target Variable

The target variable indicates whether a customer made a purchase during the future prediction period.

- `1` — Customer made a purchase during the prediction period.
- `0` — Customer did not make a purchase during the prediction period.

### Observation and Prediction Periods

| Period | Dates |
|---|---|
| Observation Period | December 1, 2010 – September 30, 2011 |
| Prediction Period | October 1, 2011 – November 30, 2011 |

RFM features were calculated using the observation period, while the target variable was constructed using transactions from the prediction period.

## Models Used

Three supervised machine learning classification algorithms were evaluated:

### 1. Logistic Regression

Used as a baseline classification model to evaluate the relationship between the RFM features and customer repurchase behavior.

### 2. Decision Tree Classifier

Used to model nonlinear relationships and decision rules based on customer purchasing behavior.

### 3. Random Forest Classifier

Used to combine multiple decision trees and evaluate whether an ensemble model improves predictive performance.

### Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

The project also includes:

- Baseline model comparisons
- Five-fold stratified cross-validation
- Hyperparameter tuning using GridSearchCV
- Validation-based model selection
- Final test evaluation

## Project Workflow

1. Load the Online Retail dataset.
2. Inspect the dataset and identify data quality issues.
3. Clean the transaction data.
4. Perform exploratory data analysis.
5. Construct customer-level RFM features.
6. Create the future purchase target variable.
7. Split the data into training, validation, and test sets.
8. Train baseline Logistic Regression, Decision Tree, and Random Forest models.
9. Evaluate baseline performance.
10. Perform five-fold stratified cross-validation and hyperparameter tuning.
11. Compare tuned models using validation metrics.
12. Select the final model.
13. Evaluate the selected model on the test set.

## Final Model Results

The Tuned Random Forest Classifier was selected as the final model based on its validation performance.

### Test Set Performance

| Metric | Score |
|---|---:|
| Accuracy | 66.99% |
| Precision | 68.66% |
| Recall | 56.52% |
| F1-score | 62.00% |
| ROC-AUC | 0.7306 |

The final model achieved a test accuracy of 66.99% and a ROC-AUC of 0.7306.

These results suggest that historical RFM features provide useful predictive information about future customer purchasing behavior, although the model's predictions are not perfect.

## Confusion Matrix

The final model was evaluated on the test set using a classification threshold of 0.50.

| | Predicted No Purchase | Predicted Purchase |
|---|---:|---:|
| Actual No Purchase | 290 | 89 |
| Actual Purchase | 150 | 195 |

### Interpretation

- **True Negatives (TN): 290** — Customers who did not make a purchase and were correctly predicted not to purchase.
- **False Positives (FP): 89** — Customers who did not make a purchase but were predicted to purchase.
- **False Negatives (FN): 150** — Customers who made a purchase but were predicted not to purchase.
- **True Positives (TP): 195** — Customers who made a purchase and were correctly predicted to purchase.

The model correctly classified 485 of the 724 customers in the test set.

## Limitations

- The model uses only three RFM features and does not incorporate other potentially useful customer characteristics.
- Customer purchase behavior may change over time, which can affect predictive performance.
- The model does not establish causal relationships between customer behavior and future purchases.
- The selected classification threshold of 0.50 may not be optimal for every business objective.
- The model may not generalize to other retail businesses or customer populations.
- The test results indicate that the model still makes both false-positive and false-negative predictions.

Future improvements could include additional customer features, alternative classification thresholds, probability calibration, gradient boosting models, and evaluation across different time periods.

## Installation

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook or JupyterLab

### 1. Clone the Repository

```bash
git clone https://github.com/kumsita0/Customer-Repurchase-Prediction.git
```

Navigate into the project directory:

```bash
cd Customer-Repurchase-Prediction
```

### 2. Install Dependencies

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

## How to Run the Notebook

1. Download the `Online Retail.xlsx` dataset from the UCI Machine Learning Repository.
2. Place the dataset in the same directory as the Jupyter Notebook.
3. Clone or download this repository.
4. Install the required dependencies.
5. Open a terminal in the project directory.
6. Launch Jupyter Notebook:

```bash
jupyter notebook
```

7. Open the project notebook.
8. Run all notebook cells in order, from beginning to end.

Running the notebook will reproduce the data preprocessing, RFM feature construction, target creation, model training, model comparisons, hyperparameter tuning, and final test evaluation workflow.

## References

Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

https://archive.ics.uci.edu/dataset/352/online+retail

- Breiman (2001)
- Chen (2015)
- Fawcett (2006)
- Hosmer, Lemeshow, and Sturdivant (2013)
- Pedregosa et al. (2011)
- Quinlan (1986)

## Additional literature
- The arXiv paper is An Exploration of Clustering Algorithms for Customer Segmentation in the UK Retail Market. 
  accelresearching.com+1
- The IEEE paper is Multivariate Discretization Based on Evolutionary Cut Points Selection for Classification. 
  PubMed
- The Information Sciences paper is EMDID: Evolutionary Multi-objective Discretization for Imbalanced Datasets.
