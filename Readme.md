# Predictive Insight Engine — 

## Overview

The **Predictive Insight Engine** is a self-contained Jupyter Notebook workflow built to transform raw Excel datasets (`.xlsx` / `.xls`) into actionable predictive insights. It automates the core stages of a data science lifecycle—from data ingestion and cleaning to exploratory analysis, machine learning modeling, and exporting final predictions—all within a single, easy-to-navigate notebook.

Whether you are forecasting sales, predicting customer churn, estimating operational metrics, or identifying key performance drivers, this engine provides a streamlined, reproducible template requiring minimal configuration.

---

## Key Features

- **Direct Excel Integration**: Reads `.xlsx` and `.xls` workbooks directly using `pandas` and `openpyxl`, supporting custom sheet selection and automatic data type inference.
- **Automated Data Preprocessing**: Detects and handles missing values (imputation or removal), eliminates duplicate rows, standardizes column names, and flags potential outliers.
- **Comprehensive Exploratory Data Analysis (EDA)**: Generates descriptive statistics, missing-value heatmaps, correlation matrices, and distribution plots to help you understand your data before modeling.
- **Intelligent Feature Engineering**: Automatically encodes categorical variables (One-Hot or Label Encoding), scales numerical features where needed, and extracts useful components (year, month, day, weekday) from date columns.
- **Multi-Model Training & Comparison**: Trains and evaluates multiple baseline and advanced algorithms side by side (e.g., Linear/Logistic Regression, Decision Trees, Random Forest, Gradient Boosting / XGBoost) using cross-validation.
- **Explainability & Insights**: Ranks feature importance to clearly highlight which variables have the strongest impact on your target outcome.
- **Exportable Results**: Saves cleaned data, model evaluation summaries, and final predictions directly to a new Excel file in the same directory for immediate sharing with stakeholders.

---

## Repository Structure

The repository is intentionally kept flat and simple, with all files placed directly in the root directory:

```text
|---Predictive insight Engine--Theorytical Aspect
├── predictive_insight_engine.ipynb   # Main analysis, modeling, and insight notebook
├── Readme.md                        # Project documentation
├── RealEstate_HousePrice_Dataset.xlsx   # Your input Excel dataset                  
└── project_dependencies.txt             # Python library dependencies
```

---

## Prerequisites & Setup

### 1. Python Environment
Ensure you have **Python 3.8 or higher** installed on your system.

### 2. Clone the Repository
```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 3. Create & Activate a Virtual Environment (Recommended)
```bash
# Create the virtual environment
python -m venv venv

# Activate on macOS / Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

**Typical dependencies included in `requirements.txt`:**
- `pandas` & `openpyxl` — Excel reading/writing and data manipulation
- `numpy` — Numerical computing
- `matplotlib` & `seaborn` — Statistical visualization
- `scikit-learn` — Data preprocessing, modeling, and evaluation metrics
- `xgboost` — High-performance gradient boosting (optional)
- `jupyter` — Running the interactive notebook

---

## How to Use

1. **Add Your Data**: Place your Excel file in the root directory alongside the notebook (for example, `dataset.xlsx`).
2. **Launch Jupyter**:
   ```bash
   jupyter notebook
   ```
3. **Open the Notebook**: Click on `predictive_insight_engine.ipynb`.
4. **Configure Your Run**: Locate the configuration cell near the top of the notebook and update the parameters to match your dataset:
   ```python
   DATA_PATH = "dataset.xlsx"        # Name of your Excel file
   SHEET_NAME = "Sheet1"             # Target sheet inside the workbook
   TARGET_COLUMN = "target"          # Exact column name you want to predict
   TASK_TYPE = "classification"      # Choose "classification" or "regression"
   TEST_SIZE = 0.2                   # Fraction of data reserved for testing
   RANDOM_STATE = 42                 # Seed for reproducible results
   ```
5. **Run All Cells**: Select **Kernel → Restart & Run All** from the menu bar.
6. **Review Outputs**: Inspect the inline charts, metric tables, and feature importance plots directly in the notebook. Any exported Excel prediction report will be saved in the same root folder.

---

## Evaluation Metrics & Outputs

Depending on your selected `TASK_TYPE`, the notebook computes and compares standard evaluation metrics:

- **Regression Tasks** (predicting continuous numbers such as revenue, price, or demand):
  - $R^2$ (Coefficient of Determination)
  - $\text{RMSE}$ (Root Mean Squared Error)
  - $\text{MAE}$ (Mean Absolute Error)
- **Classification Tasks** (predicting categories such as churn, fraud, or approval status):
  - Accuracy
  - Precision, Recall, and $F_1$-Score
  - ROC-AUC Score & Confusion Matrix

**Generated Deliverables:**
- Visual EDA report (distributions, correlations, missing data overview).
- Model comparison table showing cross-validation and test performance.
- Feature importance chart detailing the top predictive drivers.
- Exported Excel file (e.g., `predictions_output.xlsx`) containing actual values, predicted values, and prediction probabilities (for classification).

---

## Troubleshooting

- **`FileNotFoundError`**: Make sure your Excel file is in the exact same directory as `predictive_insight_engine.ipynb` and that `DATA_PATH` matches the filename (including `.xlsx` or `.xls`).
- **`ValueError: Worksheet named '...' not found`**: Double-check the exact tab name in Excel (including spaces and capitalization) and update `SHEET_NAME`.
- **`KeyError` on Target Column**: Verify that `TARGET_COLUMN` matches the column header in your Excel sheet exactly.
- **Missing Engine Error (`openpyxl` / `xlrd`)**: Run `pip install openpyxl` for `.xlsx` files or `pip install xlrd` for legacy `.xls` files.

---

## License

This project is licensed under the MIT License. Feel free to use, modify, and distribute it for personal or commercial projects.
