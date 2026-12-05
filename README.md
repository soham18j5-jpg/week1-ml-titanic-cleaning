# Week 1 – ML Fundamentals & Titanic Data Cleaning Project

Solutions for **Week 1 Assignments (1–3)** and **Mini Project 1: Titanic Survival Prediction – Data Cleaning Project**.

## Project Files

- `week1_titanic_data_cleaning.ipynb` — Complete Jupyter notebook covering Pandas EDA, mean/median imputation, `LabelEncoder` & `OneHotEncoder`, `train_test_split`, Matplotlib/Seaborn `Age` visualizations, and CSV export.
- `requirements.txt` — Python dependencies.
- `data/` — Optional folder for Kaggle's `train.csv` ([Titanic Dataset on Kaggle](https://www.kaggle.com/c/titanic/data)).

## How to Run Locally

1. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. (Optional) Download `train.csv` from Kaggle into `data/train.csv` (or the root folder). If omitted, the notebook automatically loads the real Titanic dataset via `seaborn.load_dataset("titanic")`.
4. Open and run `week1_titanic_data_cleaning.ipynb` in Jupyter, VS Code, or Google Colab.

## Outputs

Running the notebook generates:
- Summary statistics and missing-value audit tables
- Before/after imputation & survival `Age` distribution charts
- `titanic_cleaned.csv` — the cleaned, encoded dataset ready for modeling
