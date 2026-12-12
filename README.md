# 🎬 Netflix Data Cleaning and Preprocessing

## 📌 Project Overview

This project focuses on cleaning and preprocessing the Netflix Titles dataset using Python, Pandas, and NumPy.

The main objective is to improve data quality by identifying and handling missing values, checking duplicate records, standardizing text data, converting date formats, and correcting data types.

The cleaned dataset is prepared for further data analysis and visualization.

## 🎯 Project Objectives

- Understand and explore the Netflix dataset.
- Identify missing values in different columns.
- Handle missing data using appropriate techniques.
- Check and remove duplicate records if present.
- Standardize text values and remove unnecessary spaces.
- Convert date columns into a consistent format.
- Correct column data types.
- Export the cleaned dataset into CSV format.

## 📂 Dataset Information

The dataset contains information about Netflix movies and TV shows.

**Dataset Details:**
- Total Records: 8,807
- Total Columns: 12
- Data Type: Structured Data

### Dataset Columns

| Column | Description |
|---|---|
| show_id | Unique ID of each show |
| type | Movie or TV Show |
| title | Title of the content |
| director | Director's name |
| cast | Cast members |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating |
| duration | Movie duration or TV show seasons |
| listed_in | Genre or category |
| description | Short description of the content |

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 🧹 Data Cleaning Process

The following operations were performed:

1. **Data Loading:** Imported the original Netflix dataset using Pandas.
2. **Data Inspection:** Checked dataset shape, columns, and data types.
3. **Missing Value Analysis:** Identified missing values in each column.
4. **Missing Value Handling:** Replaced missing values with appropriate placeholders such as `Unknown`, `Not Rated`, and `Not Available`.
5. **Duplicate Checking:** Checked the dataset for duplicate records.
6. **Text Standardization:** Removed unnecessary leading and trailing spaces.
7. **Date Formatting:** Converted the `date_added` column into `DD-MM-YYYY` format.
8. **Column Standardization:** Standardized column names.
9. **Data Type Correction:** Verified and corrected data types.
10. **Data Export:** Saved the cleaned dataset as a CSV file.

## 📁 Project Structure

```text
Netflix-Data-Cleaning/
│
├── netflix_titles.csv
├── netflix_titles_cleaned.csv
├── netflix_data_cleaning.ipynb
├── README.md
└── .gitignore
```

## 📊 Project Results

- Analyzed 8,807 records across 12 columns.
- Identified and handled missing values.
- Checked duplicate records.
- Standardized text values and column names.
- Converted date formats.
- Prepared a cleaned dataset for further analysis.

## 🚀 Future Scope

- Perform Exploratory Data Analysis (EDA).
- Create meaningful visualizations.
- Analyze movies and TV shows by country, genre, and release year.
- Build an interactive dashboard using Power BI.

## 👨‍💻 Author
SAGAR KANTA GOUDA

**Data Analytics Project**

