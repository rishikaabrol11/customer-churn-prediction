# Customer Churn Prediction System

## Overview
This project is an end-to-end Machine Learning system that predicts whether a customer is likely to churn based on telecom usage and subscription details.

## Dataset
- Telco Customer Churn Dataset (Kaggle)
- 7,043 customer records
- 21 features
- Target variable: **Churn**

## Problem Statement
Customer churn is a major business problem for telecom companies.  
The goal of this project is to predict customer churn in advance so that retention strategies can be applied.

## Approach
- Data loading and cleaning
- Encoding categorical variables using Label Encoders
- Model training using Machine Learning
- Saving trained model and encoders using pickle
- Building an inference pipeline for new customer predictions

## Project Structure
Customer-Churn-Prediction/
├── data/
│ └── churn.csv
├── model/
│ ├── customer_churn_model.pkl
│ └── encoders.pkl
├── requirements.txt
├── README.md
