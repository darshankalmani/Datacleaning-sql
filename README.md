# Datacleaning-sql

## About the Project

This project focuses on cleaning a raw layoffs dataset using MySQL. The objective is to improve the quality of the data by removing duplicates, fixing inconsistencies, handling missing values, and formatting the data so it can be used for analysis or visualization.

The project demonstrates a typical SQL data cleaning workflow that is commonly performed before any data analysis.

---

## Technologies Used

- MySQL
- SQL

---

## Dataset

The dataset contains information about company layoffs, including:

- Company
- Location
- Industry
- Total Employees Laid Off
- Percentage Laid Off
- Date
- Company Stage
- Country
- Funds Raised

---

## Data Cleaning Process

The following steps were performed during the cleaning process:

### 1. Created a Staging Table
A duplicate of the original table was created so the raw data remained unchanged while all cleaning operations were performed on the staging table.

### 2. Removed Duplicate Records
Duplicate rows were identified using the `ROW_NUMBER()` window function and removed from the dataset.

### 3. Standardized the Data
- Removed unnecessary spaces using `TRIM()`
- Standardized company names and other text values where required
- Converted the date column into MySQL's `DATE` format

### 4. Handled Missing Values
- Replaced blank values with `NULL`
- Updated missing industry values by using information from matching company records
- Removed records where important layoff information was unavailable

### 5. Final Cleanup
Temporary columns created during the cleaning process were removed to produce the final cleaned dataset.

---

## SQL Concepts Used

- CREATE TABLE
- INSERT INTO
- UPDATE
- DELETE
- ALTER TABLE
- Window Functions (`ROW_NUMBER()`)
- Common Table Expressions (CTEs)
- JOIN
- TRIM()
- STR_TO_DATE()
- NULL Handling

---

## Project Structure

```
SQL-Data-Cleaning/
│
├── data cleaning.sql
└── README.md
```

---

## What I Learned

Working on this project helped me understand how SQL is used for real-world data cleaning tasks. Through this project, I learned how to:

- Create staging tables for safe data cleaning
- Identify and remove duplicate records
- Handle missing and blank values
- Standardize inconsistent data
- Work with date formatting in MySQL
- Prepare raw data for analysis

---

## How to Run

1. Open MySQL Workbench or any MySQL-compatible SQL editor.
2. Import the layoffs dataset.
3. Open the `data cleaning.sql` file.
4. Execute the SQL script step by step or run the complete script.
5. The cleaned dataset will be available in the staging table.

---

## Author

**Darshan K**

GitHub: https://github.com/darshankal
