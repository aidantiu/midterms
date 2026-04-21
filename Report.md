# Comparative Analysis of Supervised and Unsupervised Learning
## Child Illiteracy by Country Dataset

Group 25
- Aidan Tiu
- Carlos Jerico Dela Torre
- Rendz Daniel Besas
- Renel Andres
- 
Course: CMPE 362 - Pattern Recgnition    
Date: April 14, 2026

## 1. Executive Summary
This project compares supervised learning (regression) and unsupervised learning (K-Means clustering) using a country-level child literacy dataset. The regression objective is to predict estimated illiterate children (in millions), while clustering groups country-year records with similar education and literacy profiles.

The best regression model was Random Forest Regressor with very high predictive performance (R2 = 0.9930, MAE = 0.8587, MSE = 6.1241), outperforming Linear Regression (R2 = 0.9218). For unsupervised learning, the Elbow Method selected 3 clusters. PCA visualization showed clear separation among groups, and cluster profiling revealed distinct high-performing, moderate-risk, and high-risk literacy segments.

Overall, regression is stronger for forecasting target burden, while clustering is valuable for policy segmentation and intervention planning.

## 2. Dataset and Data Preparation (Part A)
The dataset used is child_illiteracy_by_country.csv and contains country-year literacy and education indicators.

1. Original shape: 1104 rows and 15 columns.
2. Duplicate rows found: 0.
3. Missing values found: 0.
4. Target variable: est_illiterate_children_millions.
5. Identifier columns excluded from model features: country and iso3_code.
6. Categorical variables encoded: region and income_group (one-hot encoding).
7. Features were standardized to support both regression and clustering workflows.

These preprocessing steps produced a clean and model-ready dataset without data leakage from the target.

### Figure A1. Target Distribution
![Figure A1 - Target Distribution](report_figures/fig_A1_target_distribution.png)

## 3. Supervised Learning: Regression (Part B)
An 80/20 train-test split was used to evaluate model generalization. Two models were trained:

1. Linear Regression (baseline requirement).
2. Random Forest Regressor (nonlinear benchmark).

### Performance Results
1. Random Forest Regressor: MAE = 0.8587, MSE = 6.1241, R2 = 0.9930.
2. Linear Regression: MAE = 3.7641, MSE = 68.4849, R2 = 0.9218.

Interpretation:
1. Random Forest reduced both absolute and squared errors substantially compared with Linear Regression.
2. Linear Regression still performed strongly, indicating meaningful linear structure in the data.
3. Random Forest better captured nonlinear relationships and interactions among predictors.

### Figure B1. Prediction vs Actual (Best Model)
![Figure B1 - Prediction vs Actual](report_figures/fig_B1_prediction_vs_actual.png)

### Figure B2. Regression Metrics Comparison
![Figure B2 - Regression Metrics](report_figures/fig_B2_regression_metrics.png)

## 4. Unsupervised Learning: K-Means Clustering (Part C)
K-Means was applied to the standardized feature matrix (excluding the regression target).

1. Elbow analysis was run for k values from 1 to 10.
2. The selected value was k = 3.
3. Cluster labels were added to the cleaned dataset.
4. PCA reduced high-dimensional features to 2D for visualization and interpretation.

### Cluster Outcomes
1. Cluster 0: 400 records.
2. Cluster 1: 432 records.
3. Cluster 2: 272 records.

Interpretation from cluster means:
1. One cluster reflects stronger literacy conditions, with lower learning poverty and higher foundational skills.
2. One cluster reflects moderate outcomes and transition characteristics.
3. One cluster reflects higher-risk conditions, including high learning poverty and lower foundational performance.

### Figure C1. Elbow Method
![Figure C1 - Elbow Method](report_figures/fig_C1_elbow_method.png)

### Figure C2. PCA Cluster Visualization
![Figure C2 - PCA Clusters](report_figures/fig_C2_pca_clusters.png)

## 5. Comparison and Analysis (Part D)

### 5.1 Differences Between Regression and Clustering
1. Regression is supervised and predicts a known numeric target.
2. Clustering is unsupervised and discovers natural structure without using target labels.
3. Regression outputs prediction accuracy metrics; clustering outputs segment membership and profile differences.

### 5.2 Insights from Regression
1. Estimated illiteracy burden can be predicted with high accuracy using available indicators.
2. The Random Forest model is preferable for forecasting due to much lower error and higher R2.
3. This supports practical use for quantitative planning and target estimation.

### 5.3 Insights from Clustering
1. Country-year observations can be segmented into three meaningful profiles.
2. The segmentation highlights groups requiring different policy intensity and intervention design.
3. Cluster profiling supports targeted, group-specific strategies rather than one-size-fits-all policy.

### 5.4 Which Method Is More Useful and Why
For this dataset, regression is more useful when the primary objective is estimating illiteracy burden numerically and monitoring expected changes over time.

Clustering is more useful for strategy design because it identifies groups with distinct educational risk patterns.

The strongest practical approach is combined use: regression for forecasting and clustering for targeted intervention planning.

### Figure D1. Cluster Profile Heatmap
![Figure D1 - Cluster Profile Heatmap](report_figures/fig_D1_cluster_profile_heatmap.png)

## 6. Final Conclusion
This project demonstrates that supervised and unsupervised learning provide complementary value on child literacy data. Regression delivers high-accuracy predictions of estimated illiterate children, while K-Means reveals interpretable structural groups for policy targeting.

A dual-model workflow is recommended for real-world educational planning: use regression to quantify burden and clustering to allocate interventions by group profile.
