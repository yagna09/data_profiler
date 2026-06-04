Data Profiler: Data Preprocessing & Feature Engineering
* Project Overview

This project focuses on Data Preprocessing, Data Cleaning, Exploratory Data Analysis (EDA), and Data Profiling using a customer purchase behavior dataset. The objective is to prepare raw data collected from multiple sources and generate meaningful insights for machine learning applications, particularly Customer Churn Prediction.

* Objectives
Understand the data analysis workflow.
Load data from multiple sources (CSV, JSON, SQL Database, API).
Clean and preprocess raw data.
Handle missing values and duplicate records.
Perform Exploratory Data Analysis (EDA).
Generate an automated profiling report.
Prepare data for machine learning models.
* Dataset Information

The project uses a customer dataset containing:

Column	Description
CustomerID	Unique customer identifier
Name	Customer name
Age	Customer age
Gender	Male/Female
Income	Annual income
Purchases	Number of purchases
Churn	Customer churn status
* Technologies Used
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
SQLite3
Requests
YData Profiling
* Project Workflow
Part A: Fundamentals
What is Data Analysis?
Data Science Project Lifecycle
Machine Learning Problem Statement
Understanding Tensors with NumPy
Part B: Data Acquisition

Data is collected from:

CSV File
JSON File
SQLite Database
REST API

Part C: Data Understanding & Cleaning
Data Inspection (head(), info(), describe())
Missing Value Detection
Duplicate Detection
Data Type Correction
Data Cleaning and Transformation

Part D: Exploratory Data Analysis (EDA)
Univariate Analysis
Age Distribution
Income Distribution
Purchase Distribution
Bivariate Analysis
Gender vs Purchases
Income vs Churn
Multivariate Analysis
Correlation Heatmap
Pair Plot Analysis

Part E: Data Profiling

Automated profiling report generated using:

from ydata_profiling import ProfileReport

The report includes:

Descriptive Statistics
Missing Values Summary
Correlation Analysis
Data Quality Warnings
* Key Insights
Customer income and purchase behavior influence churn.
Correlation analysis helps identify important features.
Automated profiling provides a quick overview of dataset quality.
Proper preprocessing improves machine learning performance.
* How to Run
Clone Repository
git clone https://github.com/your-username/data-profiler-project.git
Install Dependencies
pip install pandas numpy matplotlib seaborn ydata-profiling
Run Notebook

Open the notebook in Google Colab or Jupyter Notebook:

Data_Project.ipynb
* Project Structure
Data-Profiler-Project/
│
├── Data_Project.ipynb
├── customer_analysis_dataset.csv
├── customer_analysis_dataset.json
├── customer.db
├── Customer_Profiling_Report.html
├── screenshots/
└── README.md
* Learning Outcomes

Through this project, students will learn:

Data Acquisition Techniques
Data Cleaning & Preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering Concepts
Database Integration
API Data Collection
Data Profiling
Machine Learning Data Preparation

author
yagna patel 
👨‍💻 Author

Yagna Patel
