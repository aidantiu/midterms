MIDTERM PROJECT
Comparative Analysis of Supervised and Unsupervised Learning using a Kaggle Dataset
Objective
Students will:
Download a dataset from Kaggle
Apply supervised learning (regression) to predict a target variable
Apply unsupervised learning (K-Means clustering) to group data
Compare and interpret results from both approaches

Dataset Requirement
Choose any dataset from Kaggle that contains:
At least 1 numerical target variable (for regression)
Multiple numerical features (for clustering)
Suggested datasets:
House prices dataset
Student performance dataset
Car price dataset
Energy consumption dataset

Tools & Libraries
Python
pandas
numpy
matplotlib / seaborn
scikit-learn


PART A: DATA PREPARATION (20 points)
Tasks:
Download dataset from Kaggle (child illeteracy)
Load dataset using pandas
Perform:
Data cleaning (missing values, duplicates)
Feature selection
Encoding categorical variables (if needed)
Feature scaling
Output:
Cleaned dataset
Short data description (5–10 lines)
PART B: SUPERVISED LEARNING (REGRESSION) (30 points)
Tasks:
Split dataset into training and testing sets (80/20 or 70/30)
Choose a regression model:
Linear Regression (minimum requirement)
Optional: Random Forest Regressor
Train the model
Evaluate performance using:
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
Output:
Model performance metrics
Prediction vs actual graph

PART C: UNSUPERVISED LEARNING (K-MEANS CLUSTERING) (30 points)
Tasks:
Select relevant features (exclude target variable)
Standardize features
Apply K-Means clustering
Determine optimal number of clusters using:
Elbow Method
Visualize clusters (2D or PCA-based if needed)
Output:
Elbow graph
Cluster visualization
Cluster labels added to dataset


PART D: COMPARISON & ANALYSIS (20 points)
Write-up must include:
Differences between regression and clustering in this dataset
Insights from regression model (prediction purpose)
Insights from clustering (data grouping purpose)
Which method is more useful for this dataset and why


FINAL SUBMISSION REQUIREMENTS
Students must submit:
Python notebook (.ipynb)
Report (PDF)
Visualizations included
Kaggle dataset


GRADING RUBRIC
Section
Points
Data Preparation
20
Regression Model
30
K-Means Clustering
30
Analysis & Interpretation
20
Total
100



