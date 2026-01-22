# Drug Classification using Naive Bayes with Snowflake Integration

This project demonstrates an end-to-end machine learning workflow that integrates **Snowflake cloud data** with a **Naive Bayes classifier** to predict drug categories based on patient and clinical attributes.

The focus is on correct preprocessing, pipeline-based modeling, and robust evaluation.

---

## Objective

To classify drug types using structured data retrieved from a Snowflake database, while following proper machine learning engineering practices.

---

## Data Source

- **Platform:** Snowflake
- **Table:** `your_table_name`
- **Target Variable:** `DRUG`

> This project is intended for educational and demonstration purposes only.

---

## Workflow

1. Fetch data from Snowflake using SQL
2. Inspect and analyze dataset structure
3. Encode target variable
4. Apply feature preprocessing using pipelines
5. Train a Gaussian Naive Bayes classifier
6. Evaluate performance using multiple metrics

---

## Preprocessing

- **Categorical Features:** OneHotEncoded
- **Numerical Features:** Standardized
- **Tool:** ColumnTransformer
- **Pipeline:** Used to prevent data leakage

---

## Model Details

- **Algorithm:** Gaussian Naive Bayes
- **Train/Test Split:** 80 / 20 (stratified)
- **Evaluation Metrics:**
  - Accuracy
  - Balanced Accuracy
  - ROC AUC (macro, OVR)
  - Matthews Correlation Coefficient
  - Confusion Matrix
  - Classification Report

---

## How to Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
