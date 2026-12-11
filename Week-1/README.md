# Week 1 – Machine Learning: Sales Prediction

## Project Overview
This project uses a **Linear Regression** model to predict product sales from the `Quantity` and `Discount` values in the Sample Superstore dataset. The work is completed in the `Week-1.ipynb` Jupyter Notebook.

## Dataset
- **File:** Sample Superstore CSV
- **Rows:** 10,194
- **Columns:** 21
- **Target variable:** `Sales`
- **Input features:** `Quantity`, `Discount`

The dataset includes order, customer, shipping, location, product, sales, quantity, discount, and profit information.

## Machine Learning Workflow
1. Import the required Python libraries.
2. Load the CSV dataset using Pandas.
3. Inspect the dataset dimensions and data types.
4. Select `Quantity` and `Discount` as input features (`X`).
5. Select `Sales` as the target (`y`).
6. Split the data into training and testing sets:
   - Training set: 80%
   - Testing set: 20%
   - `random_state=42`
7. Create and train a `LinearRegression` model.
8. Generate predictions for the test data.
9. Evaluate the model using:
   - **Mean Squared Error (MSE)**
   - **R² Score**

## Libraries Used
- Python
- Pandas
- Matplotlib
- scikit-learn

## Requirements
Install the libraries with:

```bash
pip install pandas matplotlib scikit-learn jupyter
```

## How to Run
1. Keep `Week-1.ipynb` and the dataset CSV in the same folder.
2. Ensure the CSV filename matches the filename used in the notebook.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Week-1.ipynb`.
5. Run the cells from top to bottom.

## Dataset Filename Note
The notebook currently reads:

```python
df = pd.read_csv("samplesuperstore - samplesuperstore.csv", encoding="latin1")
```

The uploaded dataset filename is `samplesuperstore - samplesuperstore(2).csv`. Either rename the CSV to `samplesuperstore - samplesuperstore.csv`, or update the notebook's `pd.read_csv()` filename to match the actual file.

## Evaluation
The notebook prints the first 10 predicted sales values, the Mean Squared Error (MSE), and the R² Score. These metrics are used to assess the regression model's performance.

## Project Files
- `Week-1.ipynb` – notebook containing the ML workflow.
- `samplesuperstore - samplesuperstore.csv` – dataset (use the filename expected by the notebook).
- `README.md` – project documentation.
