# Netflix-Data-Analysis
Week 2 – Data Analysis using Excel Formulas and Pivot Tables
# Netflix Data Cleaning and Analysis

## Project Overview
This project focuses on cleaning and analyzing the Netflix Movies and TV Shows dataset using Microsoft Excel. The purpose is to understand the dataset, handle missing values, correct data issues, and find useful insights using Excel formulas and Pivot Tables.

## Dataset
- **Source:** [Netflix Movies and TV Shows Dataset – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original Records:** 8,807
- **Columns:** 12
- **Tools Used:** Microsoft Excel

## Data Cleaning
The following data-cleaning activities were performed:
- Checked and removed duplicate records (no exact duplicates were found).
- Identified and handled missing values.
- Replaced blank values in Director, Cast, Country, and Rating with `Not Available`.
- Corrected three duration values that were incorrectly entered in the Rating column.
- Converted Release Year values into numeric format.
- Added a Release Category column using the IF formula.

## Excel Analysis
Used Excel formulas to calculate key information from the dataset.

### Formulas Used
1. `COUNTA` – Counted the total number of titles.
2. `COUNTIF` – Counted Movies, TV Shows, and TV-MA titles.
3. `AVERAGE` – Calculated the average release year.
4. `MAX` – Found the latest release year.
5. `MIN` – Found the earliest release year.
6. `IF` – Classified titles as Recent or Older.

### Key Findings
- Total titles: **8,807**
- Movies: **6,131**
- TV Shows: **2,676**
- TV-MA rated titles: **3,207**
- Average release year: **2014.18**
- Latest release year: **2021**
- Earliest release year: **1925**

## Pivot Table Analysis

**1. Netflix Titles by Country**
- United States: **2,818 titles**
- India: **972 titles**

**2. Netflix Titles by Release Year**
- The year 2018 had the highest number of titles, with **1,147 titles**.

## Project Files
- `Netflix_Data_Cleaning.xlsx` – Excel workbook containing the cleaned dataset, formulas, and Pivot Tables.
- `Week2_Excel_Data_Analysis_Report_Final.docx` – Project report containing the analysis and screenshots.

## Repository
[View the Netflix Data Analysis Project](https://github.com/Gauravpasi23/Netflix-Data-Analysis)

## Conclusion
This project helped me practice data cleaning, Excel formulas, and Pivot Table analysis. It also helped me understand how to convert raw data into meaningful information and insights.

---
**Project Type:** Beginner Data Analytics Project  
**Tool:** Microsoft Excel  
**Dataset:** Netflix Movies and TV Shows
