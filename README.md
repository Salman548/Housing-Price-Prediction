# House Price Prediction -- Data Cleaning & Preprocessing Pipeline

This project demonstrates a complete data preprocessing pipeline for a
house price dataset using Python. The notebook explores the dataset,
identifies outliers, handles missing values, and prepares the data for
machine learning models.

The goal of this project is to build a clean and reusable preprocessing
pipeline that can be used before training regression models.

------------------------------------------------------------------------

# Project Workflow

1.  Data Loading\
2.  Exploratory Data Analysis (EDA)\
3.  Outlier Detection using Scatterplots\
4.  Missing Value Handling\
5.  Feature Encoding\
6.  Feature Scaling\
7.  Train-Test Split\
8.  Machine Learning Model Training\
9.  Model Evaluation

------------------------------------------------------------------------

# Libraries Used

-   pandas
-   numpy
-   matplotlib
-   seaborn
-   scipy
-   scikit-learn
-   xgboost

Main tools from Scikit-learn:

-   Pipeline
-   ColumnTransformer
-   SimpleImputer
-   OneHotEncoder
-   OrdinalEncoder
-   StandardScaler
-   GridSearchCV

------------------------------------------------------------------------

# Dataset

The dataset used is the House Prices dataset.

It contains multiple features related to houses such as:

-   LotArea
-   OverallQual
-   YearBuilt
-   GarageCond
-   LotFrontage
-   MSSubClass

Target variable:

SalePrice

------------------------------------------------------------------------

# Outlier Detection

Outliers are detected visually using Seaborn scatter plots.

Example:

``` python
sns.scatterplot(x='LotArea', y='SalePrice', data=df)
df.query('LotArea > 60000')
```

This helps identify extreme values that may negatively affect model
performance.

------------------------------------------------------------------------

# Data Preprocessing Pipeline

A Scikit-learn Pipeline is used to automate preprocessing steps.

The pipeline handles:

### Numerical Features

-   Missing value imputation
-   Feature scaling

### Categorical Features

-   Missing value handling
-   Encoding using OneHotEncoder / OrdinalEncoder

Example structure:

``` python
Pipeline([
    ('imputer', SimpleImputer()),
    ('scaler', StandardScaler())
])
```

------------------------------------------------------------------------

# Machine Learning Models Used

-   Linear Regression
-   Ridge Regression
-   Random Forest Regressor
-   Gradient Boosting Regressor
-   XGBoost Regressor

Model tuning is performed using:

GridSearchCV

------------------------------------------------------------------------

# Model Evaluation

Models are evaluated using:

Mean Squared Error (MSE)

Example:

``` python
mean_squared_error(y_test, y_pred)
```

------------------------------------------------------------------------

# Project Structure

    project-folder
    │
    ├── train.csv
    ├── pipeline.ipynb
    └── README.md

------------------------------------------------------------------------

# How to Run the Project

## 1 Install Dependencies

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy
```

## 2 Run the Notebook

Open the notebook:

pipeline.ipynb

Run the cells step by step.

------------------------------------------------------------------------

# Learning Outcomes

This project demonstrates:

-   Real-world dataset preprocessing
-   Outlier detection techniques
-   Handling missing values
-   Feature engineering
-   Building machine learning pipelines
-   Hyperparameter tuning with GridSearchCV
"# housing-price-prediction" 
