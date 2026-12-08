# Real-Estate-AVM-SHAP
Real Estate Automated Valuation Model using machine learning and SHAP for model explainability
# 🏡 Real Estate Automated Valuation Model (AVM) with Explainability

### Machine Learning | LightGBM | SHAP | Python

**Author:** Nandani Koranga  
**Roll Number:** 25BTCSEAI0109  
**Course Code:** 24AML201S

📌 Project Overview

This project focuses on developing a Real Estate Automated Valuation Model (AVM) using Machine Learning to estimate the fair market prices of residential properties.

The model uses property characteristics to predict house prices and applies SHAP (SHapley Additive exPlanations) to explain the factors influencing individual property valuations.

The main objective is to build an accurate, reliable, and interpretable house price prediction system that can support real estate professionals and mortgage lending decisions.

🎯 Objectives

- Develop a machine learning model for predicting residential property prices.
- Perform data preprocessing and feature engineering.
- Handle missing numerical and categorical values.
- Build automated preprocessing pipelines.
- Compare baseline and advanced regression models.
- Evaluate model performance using cross-validation and appropriate regression metrics.
- Apply SHAP to understand individual predictions.
- Generate visual explanations of important property features.

## 📊 Dataset

**Dataset:** Ames Housing Dataset  
**Source:** OpenML (Dataset ID: 42165)

Dataset details:
- 1,460 property sales.
- 81 columns, including the target variable.
- Approximately 80 property-related features.
- Numerical and categorical variables.
- Property sales from Ames, Iowa (2006–2010).

**Target Variable:** SalePrice

The target is transformed using the logarithm to reduce price skewness and support percentage-based error interpretation.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- LightGBM
- SHAP
- SciPy
- Jupyter Notebook

## ⚙️ Machine Learning Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Handling Missing Values
4. Numerical and Categorical Feature Transformation
5. Building Machine Learning Pipelines
6. Baseline Model Development
7. Advanced Model Development using LightGBM
8. Model Validation and Hyperparameter Tuning
9. Model Evaluation
10. Model Explainability using SHAP

## 🤖 Models and Techniques

The project explores multiple regression approaches:

- Dummy Regressor (Baseline)
- Ridge Regression
- Random Forest Regressor
- HistGradientBoosting Regressor
- LightGBM Regressor

LightGBM is used as the advanced pricing model.

## 🔍 Model Explainability using SHAP

SHAP is used to explain how different property characteristics influence predicted house prices.

The project includes:

- SHAP feature importance analysis.
- Local SHAP explanations.
- SHAP Waterfall Plots.
- Interpretation of factors that increase or decrease predicted property values.

These explanations help make machine learning predictions more transparent and understandable.

## 📈 Expected Applications

- Real Estate Price Estimation
- Property Valuation
- Mortgage Lending Support
- Real Estate Market Analysis
- Data-Driven Investment Research

## 💻 Installation and Setup

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Real-Estate-AVM-SHAP.git
```

Navigate to the project directory:

```bash
cd Real-Estate-AVM-SHAP
```

Install the required libraries:

```bash
pip install lightgbm shap scikit-learn pandas numpy matplotlib scipy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and run the cells.



 👩‍💻 Author

**Nandani Koranga**

Roll Number: 25BTCSEAI0109  
Course Code: 24AML201S

⭐ If you find this project interesting, feel free to explore the notebook!
