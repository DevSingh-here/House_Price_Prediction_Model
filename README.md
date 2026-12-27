# USA Housing Price Prediction – Linear Regression

## Overview
This project implements a Machine Learning model using **Linear Regression** to predict house prices based on various housing and demographic features.

The project demonstrates an end-to-end regression workflow, from data exploration and preprocessing to model training, prediction, and evaluation.

## Dataset
The USA Housing dataset contains the following features:

- Average Area Income
- Average Area House Age
- Average Area Number of Rooms
- Average Area Number of Bedrooms
- Area Population
- Price (Target Variable)
- Address

The `Address` column is excluded from the initial model.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset loading and exploration
2. Exploratory Data Analysis (EDA)
3. Missing value and duplicate checks
4. Data visualization and correlation analysis
5. Feature and target separation
6. Train-test split
7. Linear Regression model training
8. House price prediction
9. Model evaluation using MAE, MSE, RMSE, and R²

## Model Evaluation
The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Project Structure
```text
Linear-Regression/
├── dataset/
├── notebooks/
├── src/
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd Linear-Regression
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebooks/house_price_prediction.ipynb` and run the cells.

## Learning Outcomes
- Understanding supervised regression
- Performing exploratory data analysis
- Understanding correlation and feature selection basics
- Training a Linear Regression model
- Evaluating regression models
- Making predictions on new data