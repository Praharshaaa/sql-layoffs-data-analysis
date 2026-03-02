# 📊 SQL Data Cleaning & Exploratory Data Analysis Project

## 🔹 Project Overview
This project focuses on cleaning and analyzing a real-world layoffs dataset using MySQL.

The objective of this project was to:
- Remove duplicate records
- Standardize inconsistent values
- Handle null and blank values
- Convert date formats
- Perform exploratory data analysis

---

## 🛠 Tools Used
- MySQL
- MySQL Workbench
- SQL (CTEs, Window Functions, Aggregations)

---

## 🧹 Data Cleaning Steps
1. Created staging tables
2. Removed duplicate records using ROW_NUMBER()
3. Standardized industry names (e.g., Crypto variations)
4. Trimmed whitespace in company names
5. Standardized country values
6. Converted date column to DATE format
7. Handled null and blank values
8. Removed unnecessary columns

---

## 📊 Exploratory Data Analysis (EDA)

Performed analysis to identify:

- Companies with highest layoffs
- Industry-wise layoffs
- Country-wise layoffs
- Year-wise trends
- Monthly rolling totals
- Top 5 companies by layoffs each year using DENSE_RANK()

---

## 📂 Repository Structure

- data_cleaning.sql → Data preprocessing steps
- exploratory_data_analysis.sql → Analytical queries

---

## 🚀 Author
Praharsha Bheemini  
Aspiring Data Analyst