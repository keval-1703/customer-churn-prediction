# Customer Churn Analysis and Prediction

Data analysis and churn prediction project completed during my Data Analysis internship at SaiKet Systems.

The objective is to understand why telecom customers leave and build a baseline machine learning model to flag at-risk accounts using the `Telco_Customer_Churn_Dataset.csv` dataset (7,043 customer records).

## Repository Contents

- `Customer_Churn_Analysis_and_Prediction.ipynb` — Main Jupyter Notebook containing the full workflow, visualizations, and model evaluation.
- `Telco_Customer_Churn_Dataset.csv` — Raw telecom customer dataset.
- `requirements.txt` — Python dependencies needed to run the notebook locally.

## Tasks Covered

1. **Data Cleaning & Preprocessing**
   - Converted `TotalCharges` from string to numeric and imputed the 11 missing values (`tenure = 0` customers) using the column median.
   - Removed `customerID` and encoded binary and multi-class categorical features using label mapping and one-hot encoding.

2. **Exploratory Data Analysis (EDA)**
   - Measured overall churn rate (**26.54%**) and examined tenure distributions.
   - Analyzed churn trends across contract types, payment methods, and customer demographics.

3. **Customer Segmentation**
   - Grouped customers by contract type, tenure brackets (`0–12m`, `13–36m`, `37–72m`), and monthly charge tiers (`<$35`, `$35–$70`, `>$70`).
   - Found the highest churn (**69.04%**) among new month-to-month customers paying over $70/month.

4. **Churn Prediction Model**
   - Applied an 80/20 stratified train-test split and standardized continuous features (`tenure`, `MonthlyCharges`, `TotalCharges`).
   - Trained a Logistic Regression classifier achieving **80.55% accuracy** and **0.8421 ROC-AUC** on the test set.

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/keval-1703/customer-churn-prediction.git
   cd customer-churn-prediction
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the notebook:
   ```bash
   jupyter notebook Customer_Churn_Analysis_and_Prediction.ipynb
   ```
