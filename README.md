# Customer Repurchase Prediction Using Real-World Online Retail Data

## Research Question

Can Recency, Frequency, and Monetary (RFM) features derived from historical customer transactions predict whether a customer will make another purchase within the next two months?

---

## Project Overview

This project uses machine learning to predict customer repurchase behavior using real-world online retail transaction data from the UCI Machine Learning Repository.

The project applies the RFM (Recency, Frequency, and Monetary) framework to construct customer-level features and uses supervised machine learning classification models to predict future purchasing behavior.

The analysis includes data cleaning, exploratory data analysis, feature construction, model training, model comparison, hyperparameter tuning, validation, and final test evaluation.

The goal is to explore whether historical customer purchasing behavior can provide useful information for predicting future purchases.

---

## Repository Structure

```text
Customer-Repurchase-Prediction/
├── Customer_Segmentation.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── README.md
└── results/
    ├── README.md
    ├── validation_metrics.png
    ├── test_confusion_matrix.png
    └── test_roc_curve.png
```

---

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
5. Place `Online Retail.xlsx` inside the repository's `data/` folder.

The dataset is not included in this repository. Users must download it directly from UCI.

The expected dataset location is:

```text
data/Online Retail.xlsx
```

---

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

---

## Models Used

Three supervised machine learning classification algorithms were evaluated.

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

---

## Project Workflow

1. Load the Online Retail dataset.
2. Inspect the dataset and identify data quality issues.
3. Clean the transaction data.
4. Perform exploratory data analysis.
5. Construct customer-level RFM features.
6. Create the future purchase target variable.
7. Split the data into training, validation, and test sets using a stratified 60/20/20 split.
8. Train baseline Logistic Regression, Decision Tree, and Random Forest models.
9. Evaluate baseline performance.
10. Perform five-fold stratified cross-validation and hyperparameter tuning.
11. Compare tuned models using validation metrics.
12. Select the final model based on validation performance.
13. Evaluate the selected model on the test set.

---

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

These results suggest that historical RFM features provide useful predictive information about future customer purchasing behavior. The ROC-AUC indicates that the model demonstrates some ability to distinguish between customers who repurchased and those who did not during the prediction period. However, the results also indicate that predictive performance could be improved.

---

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

---

## Visual Results

### Validation Model Comparison

The following figure compares the validation performance of the original and tuned classification models using Accuracy, Precision, Recall, F1-score, and ROC-AUC.

![Validation model comparison](results/validation_metrics.png)

### Final Test Confusion Matrix

The confusion matrix illustrates the final model's predictions on the held-out test dataset.

![Test confusion matrix](results/test_confusion_matrix.png)

### Final Test ROC Curve

The ROC curve shows the model's ability to distinguish between customers who purchased and those who did not during the prediction period.

**Test ROC-AUC: 0.7306**

![Test ROC curve](results/test_roc_curve.png)

---

## Limitations

- The model uses only three RFM features and does not incorporate other potentially useful customer characteristics.
- Customer purchase behavior may change over time, which can affect predictive performance.
- The model does not establish causal relationships between customer behavior and future purchases.
- The selected classification threshold of 0.50 may not be optimal for every business objective.
- The model may not generalize to other retail businesses or customer populations.
- The test results indicate that the model still makes both false-positive and false-negative predictions.

Future improvements could include additional customer features, alternative classification thresholds, probability calibration, gradient boosting models, and evaluation across different time periods.

---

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
pip install -r requirements.txt
```

---

## How to Run the Notebook

1. Clone or download this repository.
2. Download the `Online Retail.xlsx` dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail).
3. Place the downloaded `Online Retail.xlsx` file inside the repository's `data/` folder.
4. Install the required dependencies.
5. Open a terminal in the project directory.
6. Launch Jupyter Notebook:

```bash
jupyter notebook
```

7. Open the project notebook.
8. Run all notebook cells in order, from beginning to end.

Running the notebook will reproduce the data preprocessing, RFM feature construction, target creation, model training, model comparisons, hyperparameter tuning, and final test evaluation workflow.

---

## References

### References Cited in the Research Report

- Breiman, L. (2001). Random forests. *Machine Learning, 45*, 5–32.

- Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

- Fawcett, T. (2006). An introduction to ROC analysis. *Pattern Recognition Letters, 27*(8), 861–874.

- Hosmer, D. W., Lemeshow, S., & Sturdivant, R. X. (2013). *Applied logistic regression* (3rd ed.). Wiley.

- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

- Quinlan, J. R. (1986). Induction of decision trees. *Machine Learning, 1*, 81–106.

### Additional Literature

- John, J. M., Shobayo, O., & Ogunleye, B. (2023). An exploration of clustering algorithms for customer segmentation in the UK retail market. *Analytics, 2*(4), 809–823. https://doi.org/10.3390/analytics2040042

- Ramírez-Gallego, S., García, S., Benítez, J. M., & Herrera, F. (2016). Multivariate discretization based on evolutionary cut points selection for classification. *IEEE Transactions on Cybernetics, 46*(3), 595–608. https://doi.org/10.1109/TCYB.2015.2410143

- Tahan, M. H., & Asadi, S. (2018). EMDID: Evolutionary multi-objective discretization for imbalanced datasets. *Information Sciences, 432*, 442–461. https://doi.org/10.1016/j.ins.2017.12.023
