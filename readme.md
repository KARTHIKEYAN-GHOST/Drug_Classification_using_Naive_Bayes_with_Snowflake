# Drug Classification using Gaussian Naive Bayes and Snowflake

This script retrieves a tabular dataset from Snowflake, prepares categorical and numerical features, and trains a Gaussian Naive Bayes classifier to predict the `DRUG` target column.

## Data source

The Python script connects to Snowflake using account credentials supplied in the connection configuration and executes:

```sql
SELECT * FROM "your_table_name"
```

Replace the placeholder table name and connection values with the correct values for your Snowflake environment. The script expects a `DRUG` column in the returned data.

## Workflow

1. Connect to Snowflake with `snowflake.connector`.
2. Read the query result into a pandas DataFrame and close the connection.
3. Inspect the dataframe and its columns.
4. Separate `DRUG` as the target.
5. Label-encode the target labels.
6. One-hot encode categorical feature columns and retain numerical feature columns.
7. Split the transformed data into training and test sets with `test_size=0.2`, `random_state=29`, and stratification.
8. Train `GaussianNB`.
9. Print accuracy, confusion matrix, classification report, Matthews correlation coefficient, ROC AUC attempt, and balanced accuracy.

## Technology

- Python
- Snowflake Connector for Python
- pandas and NumPy
- scikit-learn

## Setup

```bash
git clone https://github.com/KARTHIKEYAN-GHOST/Drug_Classification_using_Naive_Bayes_with_Snowflake.git
cd Drug_Classification_using_Naive_Bayes_with_Snowflake

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pandas numpy snowflake-connector-python scikit-learn
```

## Configure Snowflake securely

Edit `Naive_Bayes_implementation.py` to supply the correct Snowflake user, account, database, schema, warehouse, and table. Do not commit real passwords, tokens, or account secrets. Prefer environment variables or a secrets manager rather than hard-coding credentials.

Then run:

```bash
python Naive_Bayes_implementation.py
```

## Important implementation notes

- The current source contains placeholder Snowflake connection values and a placeholder table name. It cannot connect successfully until they are configured.
- The code uses a one-hot encoder and Gaussian Naive Bayes. Depending on the data, sparse/dense conversion and the treatment of numerical versus categorical columns may need adjustment.
- The current ROC AUC call passes arguments that do not match the usual `roc_auc_score` API for multiclass evaluation. Validate or revise that metric call before relying on it.
- This repository does not include a local dataset; the Snowflake table is the data source.
