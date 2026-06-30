# Automated Customer Data Cleaning Pipeline Python and Pandas

[Dashboard Preview](dashboard_screenshot.png)
[Download Dashboard (.pbix)](Project2_Customer_Data_Cleaning_Dashboard.pbix)
[cleaned_data.csv](https://github.com/user-attachments/files/29506097/cleaned_data.csv)

## Project Overview
In real-world business environments, raw data is rarely ready for analysis. It is often plagued by manual entry bugs, duplicate records, mismatched date formats, and missing values. 

This project demonstrates a robust, automated data-cleaning pipeline built using Python and Pandas. It takes an unstable, fragmented dataset of customer store orders and transforms it into a standardized, structured, and reliable asset ready for instant Business Intelligence BI modeling.

---

## Tech Stack and Tools
* Language: Python 3.12
* Libraries: Pandas, NumPy
* Environment: Jupyter Notebook / Anaconda

---

## The Step-by-Step Cleaning Process

### 1. Eliminating Redundancy Deduplication
* Problem: System transaction logs captured duplicate rows for identical unique transactions, artificially inflating metrics like customer lifetime value and total revenue.
* Fix: Applied drop_duplicates to prune out repeating rows while keeping the primary unique records intact.

### 2. Imputing Missing Values Null Handling
* Problem: Missing values NaN inside critical metrics like transaction costs caused formula calculation issues, while missing categorical properties customer names disrupted cohort groupings.
* Fix: Utilized numerical median-imputation to dynamically fill empty transaction amounts based on existing values. Empty text elements were systematically flagged as Unknown.

### 3. Case Normalization and Text Standardization
* Problem: Text entries suffered from inconsistent human entries e.g., john smith, Alice brown, BOB JONES, and item categories were fragmented into separate unique tags Electronics, electronics, ELEC., causing errors during group analysis.
* Fix: Used vectorized string functions str.title, str.lower, and str.replace to uniformly standardize name formatting and bridge fragmented tags back into cohesive business categories.

### 4. Structural Datetime Conversion
* Problem: Transactions mixed multiple structural layouts across a single date index column 2026-05-12, 13/05/2026, and 2026/05/14, treating dates as text strings rather than chronological values.
* Fix: Ran pd.to_datetime paired with the format equals mixed constraint to force character strings into a standardized, universally indexable native timestamp structure YYYY-MM-DD.

---

## Pro Tip Impact: Before vs. After

### Raw Messy Data
| Order_ID | Customer_Name | Order_Date | Item_Category | Amount_Spent |
| :--- | :--- | :--- | :--- | :--- |
| 101 | john smith | 2026-05-12 | Electronics | 150.00 |
| 102 | Alice brown | 13/05/2026 | electronics | NaN |
| 103 | BOB JONES | 2026/05/14 | ELEC. | 45.00 |
| 101 | john smith | 2026-05-12 | Electronics | 150.00 |
| 104 | | 2026-05-15 | Clothing | 85.50 |

### Cleaned Analysis-Ready Data
| Order_ID | Customer_Name | Order_Date | Item_Category | Amount_Spent |
| :--- | :--- | :--- | :--- | :--- |
| 101 | John Smith | 2026-05-12 | Electronics | 150.00 |
| 102 | Alice Brown | 2026-05-13 | Electronics | 85.50 Filled |
| 103 | Bob Jones | 2026-05-14 | Electronics | 45.00 |
| 104 | Unknown | 2026-05-15 | Clothing | 85.50 |

---

## Key Takeaways
* Data Reduction: Successfully stripped out 20 percent data redundancy.
* Integrity: Repaired missing elements safely without dropping core transaction entries.
* Consistency: Reduced fragmented categorization structures from 3 separate strings down to 1 single clean format.



