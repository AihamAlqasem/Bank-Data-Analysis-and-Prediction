# Bank Data Analysis and Prediction

- **Author**: Aiham Alqasem

This repository contains a data mining and prediction project for a bank dataset. The project is implemented in a Jupyter notebook (`Bank.ipynb`) that covers the full workflow from data inspection and preprocessing to model training and evaluation.

## Project Overview

- **Dataset**: `bank-full - Copy.csv` (bank marketing dataset)
- **Objective**: Prepare the data and train classification models to predict the target variable `y`
- **Learning context**: Part of my journey learning Data Mining in the Artificial Intelligence program at third year level.

## Project Steps

1. **Data Loading**
   - Load the CSV file using pandas
   - Inspect the data structure with `df.info()` and `df.describe()`

2. **Data Quality Assessment**
   - Check value distributions for all columns
   - Remove rows with extremely rare values
   - Drop missing values with `df.dropna()`

3. **Outlier Handling**
   - For numeric columns, clip values to the 1st and 99th percentiles
   - Remove duplicated rows with `df.drop_duplicates()`

4. **Categorical Encoding**
   - Convert string columns to numeric values using `LabelEncoder`

5. **Model Preparation**
   - Split the data into training and testing sets with `train_test_split`
   - Separate features `x` and target `y`

6. **Model Training and Evaluation**
   - Train a `RandomForestClassifier`
   - Train an `XGBClassifier`
   - Evaluate both models using:
     - Accuracy
     - Recall
     - Precision
     - F1 score

## Files in this Repository

- `Bank.ipynb`: Main notebook containing the entire data mining and predictive modeling workflow.
- `bank-full - Copy.csv`: Dataset used for model training and evaluation.
- `موقع البيانات.txt`: File containing dataset source information.

## Usage

1. Open `Bank.ipynb` in Jupyter Notebook or JupyterLab.
2. Install the required dependencies listed in `requirements.txt`.
3. Run the notebook cells sequentially.

## Notes

- This project is designed as a learning demonstration of data mining and classification tasks.
