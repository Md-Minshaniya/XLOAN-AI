# 🏦 X-LoanAI Enhanced

## Explainable and Fair AI for Transparent Loan Decisions

X-LoanAI Enhanced is a machine-learning-based loan approval prediction application built using Python and Streamlit.

The application predicts whether a loan application is likely to be approved or rejected. It also explains the prediction, compares multiple machine learning models, and evaluates fairness across gender and region groups.

The project was developed for educational and experimental purposes using a synthetically generated loan dataset.

---

## Project Overview

Traditional machine learning models can provide predictions without clearly explaining how those predictions were made.

X-LoanAI Enhanced addresses this problem by combining:

- Loan approval prediction
- Explainable AI
- Machine learning model comparison
- Fairness analysis
- Counterfactual suggestions
- Interactive data visualization

The application helps users understand not only the final prediction, but also the features that influenced it.

---

## Key Features

### Loan Approval Prediction

The user can enter loan application details such as:

- Gender
- Region
- Age
- Annual income
- Credit score
- Loan amount
- Loan term
- Employment years
- Number of existing loans

The trained XGBoost model returns:

- Approved or rejected decision
- Approval probability

---

### Explainable AI

The project uses SHAP to explain how individual features influenced a prediction.

The application displays:

- Factors that increased approval chances
- Factors that decreased approval chances
- Natural-language explanation
- Feature contribution chart

---

### Model Comparison

The project compares three machine learning algorithms:

- XGBoost
- Random Forest
- Logistic Regression

The models are evaluated using:

- Accuracy
- ROC-AUC score
- ROC curves
- Confusion matrix

---

### Fairness Analysis

The project evaluates whether the model produces significantly different outcomes across protected groups.

The fairness dashboard includes:

- Statistical Parity Difference
- Disparate Impact Ratio
- Equal Opportunity Difference
- Predictive Parity Difference
- Approval rate by gender
- Region-based fairness results

---

### Counterfactual Suggestions

When a loan application is rejected, the application can provide simple suggestions such as:

- Improve the credit score
- Reduce existing loans
- Apply for a smaller loan amount
- Gain additional employment experience
- Add a co-applicant

These suggestions are rule-based and are intended for educational demonstration.

---

### Data Explorer

The application allows users to explore the synthetic dataset through:

- Dataset preview
- Credit score distribution
- Income distribution
- Approval rate by credit-score range

---

## Screenshots

### Loan Prediction

![Loan Prediction](screenshots/prediction.png)

The prediction page accepts applicant information and displays the model's approval or rejection decision.

---

### Prediction Explanation

![Prediction Explanation](screenshots/explanation.png)

The explanation page displays the approval probability and the positive and negative factors that influenced the prediction.

---

### Model Comparison

![Model Comparison](screenshots/comparison.png)

The model comparison page shows accuracy, ROC-AUC scores, ROC curves, and the XGBoost confusion matrix.

---

### Fairness Dashboard

![Fairness Dashboard](screenshots/fairness.png)

The fairness dashboard displays fairness metrics and approval rates across gender and region groups.

---

## Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Web Application Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Boosting Algorithm | XGBoost |
| Models | XGBoost, Random Forest, Logistic Regression |
| Explainable AI | SHAP |
| Data Visualization | Plotly, Matplotlib |
| Model Serialization | Joblib |
| Version Control | Git, GitHub |

---

## Machine Learning Models

### XGBoost

XGBoost is used as the primary loan prediction model.

It was selected because it performs well on structured tabular data and supports probability-based classification.

The XGBoost hyperparameters are tuned using `GridSearchCV`.

---

### Random Forest

Random Forest is used as a comparison model.

It combines multiple decision trees and produces a final prediction using aggregated results.

---

### Logistic Regression

Logistic Regression is used as a simple and interpretable baseline classification model.

It helps compare the performance of a linear model with ensemble-based models.

---

## Dataset

The project uses a synthetically generated loan dataset created through `generate_data.py`.

The dataset is not collected from a real bank or financial institution.

### Input Features

- `age`
- `gender`
- `region`
- `income`
- `credit_score`
- `loan_amount`
- `loan_term`
- `employment_years`
- `existing_loans`

### Target Column

- `loan_approved`

The target contains:

- `1` for approved
- `0` for rejected

The generated data intentionally includes configurable gender bias for demonstrating fairness analysis.

This project must not be used for real financial decisions.

---

## Machine Learning Workflow

```text
Synthetic Data Generation
          ↓
Dataset Loading
          ↓
Train-Test Split
          ↓
Data Preprocessing
          ↓
Model Training
          ↓
Hyperparameter Tuning
          ↓
Model Evaluation
          ↓
Model Serialization
          ↓
Streamlit Prediction Interface
          ↓
SHAP Explanation
          ↓
Fairness Analysis
```

---

## Data Preprocessing

The project uses a Scikit-learn `ColumnTransformer`.

### Numerical Features

The following numerical features are standardized using `StandardScaler`:

- Age
- Income
- Credit score
- Loan amount
- Loan term
- Employment years
- Existing loans

### Categorical Features

The following categorical features are encoded using `OneHotEncoder`:

- Gender
- Region

The first category is dropped to reduce redundant encoded columns.

---

## Project Structure

```text
XLOAN-AI-MAIN/
│
├── app.py
├── generate_data.py
├── train.py
├── requirements.txt
├── README.md
│
├── counterfactual/
│   └── cf_gen.py
│
├── data/
│   └── loan_data.csv
│
├── fairness/
│   └── metrics.py
│
├── models/
│   ├── lr_model.pkl
│   ├── model_metrics.json
│   ├── preprocessor.pkl
│   ├── rf_model.pkl
│   ├── tuning_results.json
│   └── xgb_best.pkl
│
├── screenshots/
│   ├── prediction.png
│   ├── explanation.png
│   ├── comparison.png
│   └── fairness.png
│
└── utils/
    ├── data_loader.py
    └── visualization.py
```

---

## File Descriptions

### `app.py`

The main Streamlit application.

It provides:

- Loan input form
- Prediction result
- Approval probability
- SHAP explanation
- Model comparison
- Fairness dashboard
- Data explorer

---

### `generate_data.py`

Generates the synthetic loan dataset.

The script creates:

- Applicant details
- Financial details
- Credit information
- Loan approval values

It also includes an optional gender-bias component for fairness experiments.

---

### `train.py`

Handles model training and evaluation.

It performs:

- Dataset loading
- Feature separation
- Train-test split
- Data preprocessing
- XGBoost hyperparameter tuning
- Random Forest training
- Logistic Regression training
- Model evaluation
- Model saving
- Metric saving

---

### `fairness/metrics.py`

Contains fairness metric implementations:

- Statistical parity
- Disparate impact
- Equal opportunity difference
- Predictive parity

---

### `counterfactual/cf_gen.py`

Provides simple rule-based suggestions when the application is rejected.

---

### `utils/data_loader.py`

Provides helper functions for:

- Loading the dataset
- Loading trained models
- Loading the preprocessor
- Extracting processed feature names

---

### `utils/visualization.py`

Contains visualization functions for:

- ROC curves
- Confusion matrix
- SHAP waterfall plots
- SHAP feature contribution charts

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/USERNAME/XLOAN-AI.git
```

Replace `USERNAME` with your GitHub username.

---

### 2. Open the project folder

```bash
cd XLOAN-AI
```

---

### 3. Create a virtual environment

For Windows:

```bash
py -3.11 -m venv .venv
```

---

### 4. Activate the virtual environment

For Windows Command Prompt:

```bash
.venv\Scripts\activate.bat
```

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

---

### 5. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

---

### 6. Generate the dataset

```bash
python generate_data.py
```

This creates:

```text
data/loan_data.csv
```

---

### 7. Train the models

```bash
python train.py
```

This creates the trained model files inside the `models` folder.

Model training may take some time because XGBoost uses `GridSearchCV`.

---

### 8. Run the Streamlit application

```bash
python -m streamlit run app.py
```

Open the local URL shown in the terminal, usually:

```text
http://localhost:8501
```

---

## Recommended `requirements.txt`

```text
streamlit
pandas==2.2.3
numpy==1.26.4
scikit-learn==1.6.1
xgboost
shap
matplotlib
plotly
joblib
```

Pinning important package versions helps prevent errors while loading saved model files.

---

## Model Output Files

After running `train.py`, the following files are generated:

```text
models/xgb_best.pkl
models/rf_model.pkl
models/lr_model.pkl
models/preprocessor.pkl
models/model_metrics.json
models/tuning_results.json
```

---

## Fairness Metrics

### Statistical Parity Difference

Measures the difference in approval rates between protected groups.

A value closer to zero generally indicates more similar approval rates.

---

### Disparate Impact Ratio

Measures the ratio between the lowest and highest group approval rates.

A value closer to one indicates more similar approval outcomes.

---

### Equal Opportunity Difference

Measures the difference in true positive rates between groups.

A value closer to zero indicates similar true-positive performance.

---

### Predictive Parity Difference

Measures the difference in positive predictive value between groups.

A value closer to zero indicates more similar prediction precision.

---

## Important Limitations

- The project uses synthetic data.
- The approval logic does not represent any real bank's policy.
- The fairness analysis is an educational demonstration.
- Counterfactual suggestions are rule-based.
- SHAP values represent model influence, not guaranteed financial causation.
- The application is not intended for real loan approval decisions.
- The model should not be used in production without real data validation, regulatory review, security controls, and expert oversight.

---

## Future Improvements

- Use a verified real-world dataset
- Add authenticated user accounts
- Store prediction history
- Improve counterfactual generation
- Add model drift monitoring
- Add additional protected attributes
- Introduce API-based architecture
- Deploy the application to a cloud platform
- Add Docker support
- Improve accessibility and responsive design
- Add automated testing
- Add experiment tracking

---

