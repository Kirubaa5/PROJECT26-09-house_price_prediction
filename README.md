# PROJECT26-09-house_price_prediction
Data Analytics project to explore, visualize, and explore house price prediction  using Python (EDA + ML )

This project demonstrates a machine learning regression model to predict house prices using the Boston Housing dataset. The goal is to build a simple yet effective Linear Regression model and understand how features like average rooms per dwelling, percentage of lower status population, and pupil–teacher ratio affect house prices.

📌 Project Overview

Collected and explored the Boston Housing dataset.

Performed data analysis and visualized feature correlations.

Selected key features (rm, lstat, ptratio) to build a simple regression model.

Trained a Linear Regression model using Scikit-learn.

Evaluated the model with MAE, MSE, RMSE, and R² Score.

Visualized predictions vs actual values.

📂 Dataset

Source: Boston Housing Dataset

The dataset contains 506 rows × 14 columns, including:

rm: Average number of rooms per dwelling

lstat: % lower status population

ptratio: Pupil–teacher ratio by town

medv: Median value of owner-occupied homes in $1000s (Target)

🛠️ Tech Stack

Python 3

Libraries:

pandas → Data manipulation

numpy → Numerical calculations

matplotlib & seaborn → Data visualization

scikit-learn → Machine learning (train/test split, linear regression, evaluation)

📊 Model Performance

Mean Absolute Error (MAE): ~3.2

Root Mean Squared Error (RMSE): ~4.8

R² Score: ~0.70

(Values may vary slightly on different train/test splits)

🚀 Future Improvements

Use all features for Multiple Linear Regression.

Try Polynomial Regression for non-linear relationships.

Compare with Random Forest or XGBoost.

Perform feature scaling and regularization (Ridge/Lasso).
