# M516_Business-Project-in-Big-Data-AI

Explainable Machine Learning for Predicting Rental Prices in Germany
A Comparative Study of Linear Regression, Random Forest, and XGBoost

Student: Manav Jitubhai Luhar
Student ID: GH1051555
Module: M516 Business Project in Big Data & AI
Institution: Gisma University of Applied Sciences

Project Overview

This project investigates the application of machine learning algorithms for predicting residential rental prices in Germany using real-world housing data.

Three regression algorithms were implemented and compared:

Linear Regression
Random Forest
XGBoost

SHAP explainability was also applied to understand feature contributions within the XGBoost model.

Dataset

Dataset: Apartment Rental Offers in Germany

Source: https://www.kaggle.com/datasets/corrieaar/apartment-rental-offers-in-germany

Original dataset: 268,850 records
Original columns: 49
Sample used: 50,000 records
Target variable: totalRent
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
XGBoost
SHAP
Jupyter Notebook
Model Evaluation
Model	MAE	RMSE	R²
Linear Regression	28.56	50.94	0.99
Random Forest	23.67	48.16	0.99
XGBoost	26.95	56.44	0.98

Best-performing model: Random Forest.

Limitation: The experiment includes baseRent and serviceCharge, which are closely related to totalRent. These results should therefore be interpreted cautiously because of potential target leakage.

How to Run
Download the dataset from Kaggle.
Place immo_data.csv alongside the notebook.
Install the packages listed in requirements.txt.
Open the notebook in Jupyter.
Run all cells sequentially.
Project Outputs

The project generates rental-price visualisations, regression model comparisons, prediction plots, and SHAP explanations.

Dataset Attribution

Apartment Rental Offers in Germany, available on Kaggle.
