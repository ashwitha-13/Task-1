# Task-1
Exploratory Data Analysis on Titanic Dataset and student performance Dataset

Task Description
This project performs exploratory data analysis (EDA) on two datasets to understand their data structure, feature types, and machine learning readiness.
It is part of the AI & ML Internship – Task 1: Understanding Dataset & Data Types.

Datasets Used:

Titanic Dataset
File: train.csv
Passenger details including age, gender, class, fare, and survival status.

Students Performance Dataset
File: StudentsPerformance.csv
Student demographics and exam scores in math, reading, and writing.

Tools Used
  Python
  Pandas
  Google Colab

Work Done:
  Loaded both datasets and examined first and last records.
  Manually identified numerical, categorical, ordinal, binary, discrete, and continuous features.
  Generated dataset information tables and statistical summaries.
  Analyzed unique values in categorical columns.
  Identified target variables and input features.
  Evaluated dataset size and ML suitability.

Target Variables:
Titanic: Survived (Classification)
Students Performance: math score (Regression)

Key Observations:
  Titanic: 891 rows, missing values in Age, Cabin, and Embarked; suitable for classification.
  Students Performance: Clean dataset with no major missing values; suitable for regression.
  Categorical and ordinal features require encoding before modeling.

Conclusion:
Both datasets are suitable for machine learning after basic preprocessing. Proper data understanding helps in selecting correct preprocessing techniques and models.

Repository Structure
Task-1-Understanding-Dataset-and-Data-Types/
├── Titanic/
├── Students_Performance/
└── README.md

Author:
Ashwitha Boorla

AI & ML Internship – Task 1
