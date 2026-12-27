
# FMCG Sales Forecasting Using an Advanced Hybrid Decomposition, Deep Learning and Machine Learning Approach

## Project Overview

This project focuses on developing an advanced demand forecasting framework for the Fast-Moving Consumer Goods (FMCG) industry using Machine Learning, Deep Learning, and Time Series Analysis.

The objective is to improve demand forecasting accuracy, support inventory planning, and help businesses make better data-driven decisions.

The project explores hybrid forecasting techniques by combining LightGBM and PatchTST models.

## Problem Statement

FMCG businesses face challenges such as changing consumer demand, seasonal variations, product availability, and inventory management.

Traditional forecasting methods may not capture complex demand patterns effectively.

This project aims to develop an advanced forecasting approach to improve prediction accuracy and support better business decisions.

## Project Objectives

- Analyze historical FMCG sales data.
- Perform data preprocessing and feature engineering.
- Explore demand patterns across stores and product categories.
- Develop and evaluate forecasting models.
- Compare different forecasting approaches.
- Generate future demand predictions.
- Support business decision-making through forecasting insights.

## Dataset Description

The project uses FMCG sales data with the following characteristics:

| Description | Details |
|---|---|
| Number of Stores | 140 |
| Product Categories | 10 |
| Products | 200 |
| Time Period | 156 Weeks |
| Store-Category Series | 1,400 |
| Recorded Units | 1,404,852 |

Note: The dataset represents recorded sales rather than actual unconstrained customer demand.

## Methodology

The project follows these major stages:

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Time Series Decomposition
6. Model Development
7. Model Evaluation
8. Forecast Generation
9. Visualization and Business Insights

## Models and Techniques

The project explores the following forecasting approaches:

- LightGBM
- PatchTST
- Hybrid Forecasting Models
- Time Series Analysis
- Seasonal Decomposition

## Model Performance

The selected forecasting approach is C4a, which combines LightGBM median predictions with a small PatchTST contribution based on sales-volume groups.

| Model | Validation WAPE |
|---|---:|
| M5 - STL-DCSInformer-ETS | 0.6120 |
| M6 - MSTL-TFT-ETS | 0.4175 |
| C4a - Selected Hybrid Model | 0.4028 |

C4a achieved approximately 34% lower validation error compared with M5.

Note: These are validation results. Forecasts for the final test period were generated but deliberately left unscored.

## Technologies Used

- Python
- Machine Learning
- Deep Learning
- Time Series Forecasting
- LightGBM
- PatchTST
- Power BI
- Data Visualization

## Power BI Dashboard

The project includes a Power BI dashboard for exploring sales analysis and forecasting insights.

Dashboard file: `mesho analysis power bi dashboard.pbix`

## Future Scope

- Graph Neural Networks (GNN)
- Explainable AI using SHAP
- Reinforcement Learning
- Real-time demand forecasting
- Advanced hybrid forecasting models
- Automated forecasting dashboards

## Project Author

**Vaibhavi Parmar**

M.Tech - Artificial Intelligence and Data Science

Sigma University, Vadodara, Gujarat, India

## Project Purpose

This project is developed as part of academic research and learning in Machine Learning, Deep Learning, and Data Analytics.
