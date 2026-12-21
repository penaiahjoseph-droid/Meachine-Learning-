# Telco Customer Churn Prediction Using Logistic Regression

## Week 2 -- Machine Learning

### 1. Project Overview

This project implements a Logistic Regression machine learning model to
predict whether a telecommunications customer will leave the company
(Churn) or continue using its services.

### 2. Objective

To build and evaluate a Logistic Regression classification model using
customer information such as tenure, monthly charges, total charges,
contract type, and internet service.

### 3. Dataset Details

-   **Dataset:** Telco Customer Churn
-   **Source:** [Kaggle -- Telco Customer
    Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
-   **CSV file:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
-   **Number of records:** 7,043
-   **Number of columns:** 21
-   **Target column:** `Churn`

### 4. Technologies Used

-   Python
-   Pandas -- loading and handling dataset
-   NumPy -- numerical operations
-   Scikit-learn -- preprocessing, model training, prediction, and
    evaluation
-   Jupyter Notebook -- writing and running the program

### 5. Input Features and Target

The following five columns are selected as input features: - `tenure` -
`MonthlyCharges` - `TotalCharges` - `Contract` - `InternetService`

The target variable is `Churn`: - `No` → `0` (Customer stays) - `Yes` →
`1` (Customer leaves)

### 6. Project Workflow

1.  Load the Telco Customer Churn CSV dataset.
2.  Display the first five records.
3.  Select the input features and target column.
4.  Convert `TotalCharges` into numeric values and treat invalid entries
    as missing values.
5.  Fill missing numerical values using the median.
6.  Fill missing categorical values using the most frequent value.
7.  Scale numerical features using `StandardScaler`.
8.  Convert categorical features into numerical form using
    `OneHotEncoder`.
9.  Split the dataset into 80% training data and 20% testing data.
10. Train the Logistic Regression model.
11. Predict customer churn for the test data.
12. Calculate model accuracy using `accuracy_score`.

### 7. Model

**Algorithm:** Logistic Regression

Logistic Regression is a supervised machine learning classification
algorithm. In this project, it predicts one of two customer outcomes:
Churn (Yes) or No Churn (No).

### 8. Expected Output

-   First five rows of the dataset
-   Preprocessed dataset values
-   Predicted customer churn values (0 or 1)
-   Predicted customer churn labels (Yes or No)
-   Model accuracy in percentage

### 9. How to Run the Project

1.  Keep `Week2.ipynb` and `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the
    same folder.
2.  Open `Week2.ipynb` using Jupyter Notebook or JupyterLab.
3.  Ensure the required Python libraries are installed.
4.  Run the notebook cells from top to bottom.

Install the required libraries if needed:

``` bash
pip install pandas numpy scikit-learn jupyter
```

### 10. Project Files

-   `Week2.ipynb` -- Jupyter Notebook containing the implementation.
-   `WA_Fn-UseC_-Telco-Customer-Churn.csv` -- Dataset used for training
    and testing.
-   `README.md` -- Project documentation.

### 11. Conclusion

The project uses Logistic Regression to classify customers as likely to
churn or stay based on selected customer details. The model is evaluated
using accuracy on the testing dataset.
