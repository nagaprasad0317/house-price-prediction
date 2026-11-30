# House Price Prediction

A machine learning regression project that predicts median house values across California districts using **Python** and **Scikit-learn**.

## Overview
- **Dataset:** California Housing Dataset (`20,640` records, `8` input features including median income, house age, average rooms, and geographic coordinates).
- **Goal:** Compare a simple linear baseline against an ensemble tree model to accurately predict median house prices (`MedHouseVal`).

## Workflow
1. **Data Loading & Inspection:** Loaded the dataset via `sklearn.datasets.fetch_california_housing` and verified zero missing values.
2. **Exploratory Data Analysis (EDA):** Built a correlation heatmap and scatter plots using `Matplotlib` and `Seaborn`, identifying **Median Income (`MedInc`)** as the strongest price driver (`0.69` correlation).
3. **Model Training & Evaluation:** Split the data (80% train / 20% test) and trained both **Linear Regression** and **Random Forest Regressor** models.
4. **Visualization:** Plotted actual vs. predicted house prices to evaluate prediction accuracy.

## Results

| Model | R² Score |
| :--- | :---: |
| Linear Regression | 0.58 |
| **Random Forest Regressor** | **0.81** |

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Google Colab / Jupyter Notebook

## Files
- [`housepriceprediction.ipynb`](housepriceprediction.ipynb) — Complete notebook with EDA, model training, evaluation, and visualizations.
