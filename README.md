# Bank GoodCredit – Credit Risk Prediction

## Project Overview

This project focuses on developing a Machine Learning model to predict the creditworthiness of existing credit card customers for Bank GoodCredit.

The main objective is to identify customers with good and bad credit histories using historical account information, payment behaviour, customer enquiries and demographic features.

The model aims to help the bank identify potential credit risks and improve its credit risk assessment process.

## Business Problem

Banks face challenges in identifying customers who may default on their credit obligations.

This project uses historical customer information to predict whether a customer belongs to the good-credit or bad-credit category.

**Target Variable:** `Bad_label`

| Value | Description |
|---|---|
| 0 | Good credit history |
| 1 | Bad credit history (30 DPD+ bucket) |

**Client Benchmark:** Gini score of 37.9.

## Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess customer data.
- Identify important factors associated with credit risk.
- Perform feature engineering.
- Build and compare Machine Learning models.
- Evaluate models using Gini and other classification metrics.
- Perform decile-based rank ordering.
- Identify important features using feature importance and gain.

## Dataset Description

The project involves three primary datasets:

| Dataset | Description |
|---|---|
| Cust_Account | Customer account information and payment history |
| Cust_Enquiry | Historical customer credit enquiry information |
| Cust_Demographics | Customer demographic features and target variable |

The demographic dataset contains 79 anonymized features.

*Note: Original customer records are not included in this repository because of data privacy and confidentiality requirements.*

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SQLAlchemy
- MySQL
- Jupyter Notebook

## Project Workflow

### 1. Data Collection
- Connected to the MySQL database.
- Retrieved customer account, enquiry and demographic information.
- Examined the structure of the datasets.

### 2. Data Cleaning and Preprocessing
- Checked missing values.
- Identified duplicate records.
- Handled incorrect data types.
- Converted date columns.
- Prepared customer-level datasets.

### 3. Exploratory Data Analysis
- Target variable distribution.
- Missing value analysis.
- Numerical feature distributions.
- Correlation analysis.
- Outlier analysis.

### 4. Feature Engineering

Created customer-level features using account and enquiry information.

Examples:

- Credit utilization ratio.
- Number of customer accounts.
- Account age.
- Last payment recency.
- Number of enquiries in the last 90 days.
- Number of enquiries in the last 365 days.
- Average enquiry amount.

### 5. Feature Selection
- Examined feature relationships.
- Evaluated feature importance.
- Used XGBoost gain and permutation importance.

### 6. Machine Learning Models

The following algorithms were compared:

1. Logistic Regression
2. Random Forest
3. XGBoost Classifier

### 7. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Gini coefficient
- PR-AUC
- Confusion Matrix
- ROC Curve
- Rank Ordering

### 8. Hyperparameter Tuning

RandomizedSearchCV and Stratified K-Fold Cross-Validation were used to optimize model parameters.

## Model Evaluation Results

The final model results will be added after running the complete analysis on the actual project dataset.

| Evaluation Metric | Result |
|---|---|
| Accuracy | 0.6910041841004184 |
| Precision | 0.07295850066934405 |
| Recall | 0.5422885572139303 |
| F1-score | 0.12861356932153392 |
| ROC-AUC | 0.6769917610028042 |
| Gini Score | 35.39835220056084 |


**Client Benchmark Gini:** 37.9

## Gini Calculation

The Gini coefficient is calculated using:

Gini = (2 × 0.68 - 1) × 100 = 36

The final model will be compared with the client's benchmark using a comparable evaluation methodology.

## Rank Ordering

Decile analysis is performed to evaluate whether customers with higher predicted credit risk have higher actual bad-credit rates.

Customers are divided into ten risk groups, from the highest-risk decile (10) to the lowest-risk decile (1).

The results will help understand the model's ability to distinguish between different customer risk levels.

## Business Benefits

- Helps identify potentially high-risk customers.
- Supports credit risk assessment.
- Helps prioritize customer monitoring.
- Provides insights into repayment and credit utilization behaviour.
- Supports data-driven banking decisions.

## Project Structure

```text
Bank-GoodCredit-Credit-Risk-Prediction/
│
├── notebooks/
│   └── Bank_GoodCredit_Analysis.ipynb
│
├── visualizations/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Bank-GoodCredit-Credit-Risk-Prediction.git
```

### 2. Navigate to the project folder

```bash
cd Bank-GoodCredit-Credit-Risk-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure database access

Configure your authorized database credentials through environment variables.

Do not store passwords or confidential information in the notebook.

### 5. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Bank_GoodCredit_Analysis.ipynb` and execute the notebook cells in order.

## Future Improvements

- Improve feature engineering using detailed payment history.
- Experiment with additional ensemble learning techniques.
- Optimize classification thresholds based on business requirements.
- Improve model explainability using SHAP.
- Evaluate model stability and fairness.
- Monitor model performance after deployment.

## Conclusion

This project demonstrates the application of Data Science and Machine Learning techniques to a banking credit risk problem.

By analyzing customer account behaviour, payment history and credit enquiries, the project aims to develop a model that can distinguish between good-credit and bad-credit customers.

The final model will be evaluated using Gini coefficient, classification metrics and decile-based rank ordering against the client's benchmark.

---

**Project Category:** Data Science | Machine Learning | Banking

**Project Reference:** DataMites PR-0015

**Developed using:** Python and Machine Learning
