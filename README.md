# Task 2 – Data Cleaning & Feature Engineering

## 📌 Project Overview

This project focuses on cleaning and preprocessing the **Stack Overflow Developer Survey 2025** dataset to make it suitable for further Exploratory Data Analysis (EDA).

The main objective is to handle missing values, standardize categorical data, create meaningful features, validate the dataset, and prepare a structured dataset for future analysis.

## 📂 Dataset Information

- **Dataset:** Stack Overflow Developer Survey 2025
- **File Name:** `so_dev_survey.csv`
- **Data Format:** CSV
- **Tool Used:** Jupyter Notebook

The dataset contains responses from developers about their programming experience, technologies, programming languages, and other professional details.

## 🛠️ Technologies & Libraries Used

- **Python** – Main programming language
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development environment

## 🎯 Objectives

1. Load and inspect the original dataset.
2. Identify missing values and analyze their distribution.
3. Handle missing values appropriately.
4. Standardize categorical data.
5. Perform feature engineering.
6. Validate the cleaned dataset.
7. Prepare the final dataset for Exploratory Data Analysis.

## 🔄 Data Preprocessing Steps

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Stack Overflow survey CSV file using Pandas.
- Created a working copy to preserve the original dataset.

### 2. Data Inspection
- Checked dataset dimensions using `shape`.
- Inspected column names and data types.
- Used `info()` and `describe()` to understand the dataset.
- Identified numerical and categorical columns.

### 3. Missing Value Analysis
- Calculated missing values in each column.
- Analyzed missing value percentages.
- Identified columns with significant missing data.
- Applied appropriate handling techniques based on data types and column importance.

### 4. Data Standardization
- Standardized categorical values.
- Removed unnecessary leading and trailing whitespaces.
- Maintained consistency in categorical responses.
- Preserved the original meaning of survey responses.

### 5. Feature Engineering

Created additional features to make developer experience and programming-language diversity easier to analyze.

**Features created:**

| Feature | Description |
|---|---|
| `YearsCode_Num` | Converts coding experience into numerical values. |
| `Coding_Experience_Level` | Categorizes developers based on coding experience. |
| `Programming_Language_Count` | Calculates the number of programming languages a developer has worked with. |
| `Language_Diversity_Level` | Categorizes developers based on programming-language diversity. |

These features help transform raw survey responses into meaningful information for further analysis.

### 6. Data Validation

After preprocessing, the dataset was validated by checking:

- Final dataset dimensions.
- Remaining missing values.
- Duplicate records.
- Data types.
- Newly created feature columns.

## 📊 Final Dataset Results

| Metric | Result |
|---|---:|
| Final Rows | 1,882 |
| Final Columns | 176 |
| Total Missing Values | 115,745 |
| Duplicate Rows | 0 |

**Final Dataset Shape:** `(1882, 176)`

Note: Missing values are retained where appropriate rather than removing potentially useful survey information.

## 📁 Project Structure

```text
Task-2/
│
├── so_dev_survey.csv
├── Task_2.ipynb
├── stackoverflow_cleaned.csv
└── README.md
```

## 💡 Key Learnings

- Learned practical data-cleaning techniques using Pandas.
- Understood how to analyze and handle missing values.
- Improved knowledge of categorical data standardization.
- Learned feature engineering to create meaningful analytical variables.
- Understood the importance of data validation.
- Gained practical experience working with a real-world survey dataset.

## 🚀 Outcome

Successfully performed data cleaning, preprocessing, feature engineering, and validation on the Stack Overflow Developer Survey 2025 dataset.

The resulting dataset is structured and prepared for the next stage: **Exploratory Data Analysis (EDA).**

---

**Project:** Data Analytics – Task 2  
**Dataset Source:** Stack Overflow Developer Survey 2025  
**Environment:** Jupyter Notebook  
**Language:** Python
