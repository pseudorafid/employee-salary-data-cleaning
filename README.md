# Employee Salary Data Cleaning

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-2.0+-green.svg)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/numpy-1.24+-lightgrey.svg)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📋 Overview

This repository contains a **cleaned and standardized employee salary dataset** ready for HR analytics, compensation benchmarking, and workforce planning. The raw data underwent a rigorous cleaning pipeline built with **Pandas** and **NumPy** to resolve inconsistencies in salary formats, data types, and missing values.

The final output — `cleaned_Data.csv` — is a structured, analysis‑ready file containing 20 employee records with uniform numeric fields and minimal nulls.

## 📁 Cleaned Dataset Description

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `ID` | `int64` | Unique employee identifier |
| `Name` | `object` | Employee full name (title case) |
| `Gender` | `object` | Employee gender (`Male` / `Female`), one missing value retained for transparency |
| `Age` | `float64` | Age in years (decimal values indicate precise age at time of recording) |
| `Experience` | `float64` | Total years of professional experience (decimal precision retained) |
| `Salary` | `float64` | Annual gross salary in **INR** (Indian Rupees) |

### Sample Preview (`cleaned_Data.csv`)

| ID | Name | Gender | Age | Experience | Salary |
|---:|:------|:-------|----:|-----------:|-------:|
| 1 | Rahul | Male | 28.0 | 5.0 | 800000.0 |
| 2 | Priya | Female | 25.0 | 2.0 | 500000.0 |
| 3 | Amit | Male | 30.0 | 7.0 | 1200000.0 |
| 4 | Neha | Female | 29.5 | 3.0 | 600000.0 |
| 5 | Rohit | Male | 35.0 | 10.0 | 988235.2941176471 |

*Full dataset contains 20 rows.*

## 🧹 Data Cleaning Process (Pandas & NumPy)

The following transformations were applied to convert raw, messy data into the final cleaned file:

### 1. Salary Standardization & Currency Conversion
- **Challenge:** Raw salary values were stored as mixed strings (e.g., `"8 LPA"`, `"₹8,00,000"`, `"988235.294"`).
- **Solution:**  
  - Used `pd.Series.str.extract()` with regex to isolate numeric values.  
  - Converted extracted strings to `float64` using `pd.to_numeric()`.  
  - Applied a **conversion factor** to normalize all amounts to annual INR (e.g., multiplying lakhs by 100,000).  
- **Result:** Every salary in `cleaned_Data.csv` is a precise `float64` value in INR.

### 2. Age & Experience Precision Handling
- **Challenge:** Some age and experience values were recorded as decimals (e.g., `29.5` years).  
- **Solution:**  
  - Retained original decimal precision using `float64` dtype to avoid information loss.  
  - Validated that all values fall within reasonable ranges (Age: 18‑65, Experience ≤ Age‑18) using `np.where()`.

### 3. Missing Value Management
- **Challenge:** One `Gender` field was blank (see row 10: Pooja).  
- **Solution:**  
  - Left the missing value as `NaN`/empty to maintain data integrity.  
  - The decision to not impute was deliberate—this allows downstream users to decide on imputation strategies based on their specific analysis needs.  
- **Outcome:** No critical salary or experience fields contain nulls.

### 4. Data Type Enforcement
- **Pandas Methods Used:** `astype()` to enforce `int64` for `ID` and `float64` for numeric columns.  
- **Date Handling:** (If raw data contained hire dates) Converted to `datetime64[ns]` using `pd.to_datetime()`.

### 5. Duplicate Removal & Deduplication
- **Method:** `df.drop_duplicates(subset=['ID'], keep='first')`  
- **Result:** Ensured each `ID` appears exactly once in the final dataset.

## 🛠️ Tech Stack

- **Language:** Python 3.9+
- **Core Libraries:**  
  - **Pandas** – DataFrame manipulation, string cleaning, type conversion  
  - **NumPy** – Numeric operations, conditional logic (`np.where`)  
- **Environment:** Jupyter Notebook / Python Script

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Pandas and NumPy installed

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/employee-salary-cleaning.git
   cd employee-salary-cleaning
