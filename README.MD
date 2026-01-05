📊 Data Cleaning & Preprocessing Project
📌 Project Overview

This project focuses on cleaning raw data and making it suitable for analysis and machine learning models.
Real-world data is often messy, incomplete, and inconsistent. In this project, I applied systematic data cleaning techniques using Python to handle missing values, duplicates, incorrect data types, inconsistent formats, and outliers.

🎯 Objective

Convert raw data into clean, reliable data

Improve data quality for analysis & modeling

Apply industry-standard data cleaning practices

Prepare data for EDA and ML models

🗂 Data Collection

Data can come from multiple sources:

Web Scraping

Databases

APIs

Surveys

These sources usually produce raw data, which contains errors and inconsistencies.

⚠️ Problems in Raw Data

Raw data typically has the following issues:

Missing values

Duplicate records

Spelling errors

Outliers (extreme values)

Incorrect data types

Inconsistent formatting

Example: Male, M, m, Female, F, f

🧹 What is Data Cleaning?

Data Cleaning is the process of:

Detecting, correcting, and handling errors in raw data to make it suitable for analysis and modeling.

🔍 Step 1: Data Inspection & Exploration

Before cleaning, I first understood the data.

✔️ Checks performed:

Data types of each column

Numerical

Categorical

Date/Time

Missing values

Duplicate rows

Inconsistencies in values

✔️ Techniques used:

Summary statistics (mean, median, count)

Distribution analysis

Histogram

Box plot

info() for data types and non-null counts

Frequency count for categorical data

Visual inspection using conditional checks

🧩 Step 2: Handling Missing Values

Missing values were handled based on data type and percentage of missing data.

🔹 Strategies used:
1. Delete Rows / Columns

If more than 50% data is missing, the row or column is removed.

2. Imputation (Filling Missing Values)

Numerical columns:

Mean

Median

Mode

Categorical columns:

Mode

Unknown category

3. Time Series Data

Forward Fill

Backward Fill (used for date-time columns)

4. Predictive Imputation

Used machine learning models to predict missing values when enough related features were available.

🔑 Special Case Handling

Primary Key (Customer_ID)

Should never contain null values

Rows with missing primary keys were removed

Price Column

~15% values missing

85% values present

Used other features to predict missing prices

🔤 Step 3: Fixing Inconsistent Formatting

Handled inconsistent text and formatting issues.

✔️ Fixes applied:

Standardized categories

Male, m, M → Male

Female, f, F → Female

Converted all text to lowercase

Removed extra spaces

' AM ' → 'AM'

Standardized:

Currency formats

Date formats

🔁 Step 4: Handling Duplicates

Duplicates can affect analysis and model performance.

✔️ Actions taken:

Removed duplicate rows

Checked duplicates using primary key

Removed near-duplicate records

🔄 Step 5: Correcting Data Types

Converted columns into most preferred formats:

Data Type	Converted To
Numerical	int / float
Categorical	object
Date/Time	datetime

This ensures:

Better performance

Correct analysis

ML model compatibility

📈 Step 6: Handling Outliers

Outliers were treated carefully.

🔹 Types of Outliers:
1. Genuine Outliers

Example: House prices

Normal house: 1–2 Cr

Villa: 5–6 Cr

These were kept, as they represent real scenarios.

2. Error Outliers

Data entry mistakes

Unrealistic values

These were removed

✔️ Techniques used:

IQR (Interquartile Range)

Z-Score

Domain knowledge

Data transformation (if required)

🛠 Tools & Technologies

Python

Pandas

NumPy

Matplotlib / Seaborn (for inspection)

Scikit-learn (for predictive imputation)

📌 Final Outcome

After cleaning:

Data became consistent, complete, and reliable

Suitable for:

Exploratory Data Analysis (EDA)

Machine Learning models

Business insights