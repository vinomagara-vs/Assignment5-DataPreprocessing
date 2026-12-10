# Assignment5-DataPreprocessing
**Project Overview**

This project focuses on cleaning and preprocessing a diabetes patient dataset to improve data quality and prepare it for machine learning.
The dataset contains patient information and medical measurements such as Age, BMI, HbA1c, Urea, Creatinine, and Cholesterol.
The main objective is to identify and handle missing values, inconsistent categorical data, duplicate records, and extreme outliers. Feature encoding and scaling are also performed to make the dataset suitable for machine learning models.

**Technologies Used**

Python: Data preprocessing and analysis

Pandas: Data cleaning and manipulation

NumPy: Numerical operations

Matplotlib & Seaborn: Data visualization

Scikit-learn: Missing value imputation, categorical encoding, and feature scaling

Google Colab: Project development

**Data Preprocessing Steps**

**1. Data Loading and Exploration**

Loaded the diabetes dataset using Pandas.

Examined the dataset structure, dimensions, and data types.

Identified numerical and categorical columns.

Generated descriptive statistics to understand the distribution of numerical features.

**2. Data Cleaning**

Renamed columns to improve readability and consistency.

Standardized inconsistent values in the Gender column (f to F).

Removed unwanted spaces from the CLASS column.

Checked for duplicate records and confirmed that no exact duplicate rows were present.

**3. Missing Value Handling**

Identified missing values in numerical and categorical columns.

Replaced missing numerical values using the respective column mean.

Replaced missing categorical values using the most frequent value (mode).

Combined the cleaned numerical and categorical columns into a single DataFrame.

Verified that no missing values remained.

**4. Outlier Detection and Handling**

Used descriptive statistics and box plots to examine numerical features.

Retained extreme values in AGE, HbA1c, and BMI because they may contain important medical information.

Applied percentile-based filtering to remove extreme values in Creatinine (Cr) and Urea.

Used the Interquartile Range (IQR) method to filter extreme values in lipid-related columns.

Reduced the dataset from 1,009 to 911 records after outlier filtering.

**5. Categorical Encoding**

Applied Label Encoding to convert the Gender column into numerical values.

Converted Female (F) to 0 and Male (M) to 1.

Created a new column named Gender_encoded.

**6. Feature Scaling**
Applied StandardScaler to AGE, Urea, Cr, and Chol. Standardized the selected numerical features to have a mean of approximately 0 and a standard deviation of 1. Selected standardization over Min-Max normalization because it maintains relative variation without restricting values to a fixed range. This helps prevent features with larger numerical values from dominating scale-sensitive machine learning algorithms.

**Project Outcome**

Successfully completed the data preprocessing activities, including standardizing column names and categorical values.
Handling missing values in numerical and categorical features and checking for duplicate records, Identifying and filtering extreme outliers, Converting categorical features into numerical values and Standardizing selected numerical features.
