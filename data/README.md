# Dataset

This folder contains instructions for obtaining the dataset used in the Customer Repurchase Prediction project.

## Dataset Source

The dataset used in this project is the **Online Retail dataset** from the UCI Machine Learning Repository.

- **Dataset Name:** Online Retail
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 352
- **Dataset Link:** https://archive.ics.uci.edu/dataset/352/online+retail
- **DOI:** https://doi.org/10.24432/C5BW33

## How to Obtain the Dataset

1. Visit the [UCI Online Retail dataset page](https://archive.ics.uci.edu/dataset/352/online+retail).
2. Download the dataset.
3. Extract the downloaded files if necessary.
4. Locate the Excel file named `Online Retail.xlsx`.
5. Place `Online Retail.xlsx` inside this `data` folder.

The dataset is not included in this repository. Users must download it directly from the UCI Machine Learning Repository.

## Expected File Location

After downloading the dataset, the file should be placed at the following location within the repository:

```text
data/
└── Online Retail.xlsx
```

The Jupyter Notebook uses this file path to load the dataset during the data preprocessing and analysis workflow.

## Dataset Usage

The dataset is used for data cleaning, exploratory data analysis, customer-level RFM feature construction, and machine learning model development to predict future customer repurchase behavior.
