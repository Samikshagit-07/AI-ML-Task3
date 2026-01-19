# AI-ML-Task3
AI & ML Internship - Task 3:

EXPLORATORY DATA ANALYSIS (EDA)

PROJECT OVERVIEW

This repository contains the third task of my AI & ML internship. The goal of this project is to perform a comprehensive Exploratory Data Analysis (EDA) on the Iris Dataset using Python to understand data patterns, identify outliers, and discover relationships between features. 

TOOLS USED

Language: Python  
Environment: Google Colab  
Libraries: Pandas, Matplotlib, Seaborn  

KEY TASKS PERFORMED

Data Inspection: Loaded the dataset and checked for missing values and basic statistics.  
Numerical Distribution: Plotted histograms with KDE to understand the spread of features like Sepal and Petal measurements 
Categorical Analysis: Used count plots to verify the balance of species in the dataset.  
Outlier Detection: Implemented box plots to identify data points that fall outside the typical range.  
Correlation Analysis: Created a heatmap to visualize the relationships between different variables.  

KEY INSIGHTS FOUND

Feature Importance: Petal length and petal width show a very high positive correlation, making them critical features for species prediction.  
Species Separation: The Setosa species is easily distinguishable from the others based on petal size.  
Outliers: Minor outliers were detected in the sepal_width feature, which may require further handling in predictive modeling.

REPOSITORY STRUCTURE

EDA_Task_3.ipynb: The Google Colab notebook containing the code and visualizations.  
README.md: Project documentation and summary of findings.
