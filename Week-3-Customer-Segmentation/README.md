# Customer Segmentation using K-Means Clustering

## Project Overview

This project performs customer segmentation using the **K-Means
Clustering** algorithm. It groups mall customers according to their
annual income and spending score. The aim is to identify customer
segments with similar spending behaviour so that businesses can
understand their customers and plan suitable marketing strategies.

## Dataset

**File:** `Mall_Customers.csv`

The dataset contains **200 records** and **5 columns**:

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `CustomerID`                        Unique customer identification
                                      number

  `Gender`                            Customer gender

  `Age`                               Customer age

  `Annual Income (k$)`                Customer's annual income in
                                      thousands of dollars

  `Spending Score (1-100)`            Spending score assigned to the
                                      customer
  -----------------------------------------------------------------------

The analysis checks missing values and duplicate records before
clustering. In the supplied dataset, no missing values or duplicate
records were found.

## Technologies and Libraries Used

-   Python
-   Jupyter Notebook
-   Pandas -- data loading and manipulation
-   NumPy -- numerical operations
-   Matplotlib -- data visualization
-   Seaborn -- statistical visualization
-   Scikit-learn -- feature scaling, K-Means clustering and evaluation

## Project Workflow

1.  Load the customer dataset using Pandas.
2.  Display the first five records.
3.  Explore the dataset using shape, information and descriptive
    statistics.
4.  Check missing values and duplicate records.
5.  Study the distributions of Annual Income and Spending Score.
6.  Create histograms and box plots for the selected features.
7.  Select `Annual Income (k$)` and `Spending Score (1-100)` for
    clustering.
8.  Scale the selected features using `StandardScaler`.
9.  Apply the Elbow Method and calculate WCSS for different cluster
    counts.
10. Train the K-Means model with **5 clusters**.
11. Assign each customer to a cluster.
12. Display cluster centroids and visualize the customer groups.
13. Calculate the Silhouette Score.
14. Summarize and interpret the customer segments using their average
    income and spending score.

## Algorithm

### K-Means Clustering

K-Means is an unsupervised machine learning algorithm that divides data
points into a selected number of clusters based on similarity. It
assigns each customer to the nearest cluster centroid and updates the
centroids until the clusters stabilize.

### Feature Scaling

`StandardScaler` is used to standardize Annual Income and Spending Score
before clustering. Scaling helps prevent a feature's numerical range
from dominating the distance calculation.

### Elbow Method

The Elbow Method compares the Within-Cluster Sum of Squares (WCSS) for
different values of K. The point where the reduction in WCSS begins to
slow down helps identify a suitable number of clusters. This notebook
uses **K = 5** for the final model.

### Silhouette Score

The Silhouette Score evaluates how well customers fit within their
assigned clusters compared with other clusters. A higher score generally
indicates better-separated and more cohesive clusters.

## Visualizations and Expected Outputs

Running the notebook produces:

-   First five rows of the dataset
-   Dataset shape and information
-   Missing-value and duplicate-record counts
-   Descriptive statistics
-   Annual Income and Spending Score histograms
-   Box plots for the selected features
-   Selected and scaled feature values
-   Elbow Method graph
-   Customer cluster assignments
-   Cluster centroid values
-   Customer segmentation scatter plot with centroids
-   Silhouette Score
-   Cluster summary and customer-segment interpretation

## Customer Segment Interpretation

The project summarizes each cluster using customer count, average annual
income and average spending score. The interpretation groups customers
broadly into categories such as:

-   High Income -- High Spending
-   High Income -- Low Spending
-   Low Income -- High Spending
-   Low Income -- Low Spending
-   Average Income / Spending Customers

The exact customer counts and average values are generated when the
notebook runs. Cluster labels are numeric identifiers and do not have a
fixed meaning by themselves.

## How to Run the Project

### 1. Install the required libraries

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 2. Keep the files together

Place these files in the same project folder:

``` text
Customer-Segmentation/
├── Mall_Customers.csv
├── Week3_Customer_Segmentation.ipynb
└── README.md
```

### 3. Open the notebook

Start Jupyter Notebook:

``` bash
jupyter notebook
```

Open `Week3_Customer_Segmentation.ipynb` and run the cells from top to
bottom.

**Note:** The notebook reads the dataset using
`pd.read_csv("Mall_Customers.csv")`, so the CSV file should be in the
notebook's working directory and should have that exact filename.

## Conclusion

This project uses K-Means Clustering to segment mall customers based on
Annual Income and Spending Score. Exploratory Data Analysis helps
understand the dataset, the Elbow Method supports the selection of the
cluster count, and the Silhouette Score evaluates the clustering result.
The resulting customer groups can help businesses understand spending
patterns and develop more targeted marketing strategies.
