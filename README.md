# WEEK 1 INTERNSHIP REPORT
## HR Data Collection & Preparation

**Submitted by:** [Your Name]

**Organization:** [Internship Company Name]

**Task:** Week 1 – Data Collection & Preparation

### 1. Introduction

Human Resource Analytics involves collecting, processing and analyzing employee-related data to support organizational decision-making. This task focuses on preparing a structured and reliable HR dataset by identifying and resolving common data quality issues.

### 2. Objective

The objective of this task is to collect, clean, standardize and validate HR-related data to ensure its accuracy, consistency and readiness for further analysis.

### 3. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- CSV and Excel

### 4. Data Collection

A simulated HR dataset was generated using Python and NumPy. The dataset initially contained 510 records, including 10 intentionally introduced duplicate records, and 12 attributes.

The dataset includes employee demographics, department, job role, salary, experience, performance rating, attendance, job satisfaction, joining date and attrition status.

Missing values, inconsistent formats and invalid numerical values were intentionally introduced to simulate real-world HR data quality challenges.

### 5. Data Cleaning Methodology

**Data Inspection:** The dataset was examined using descriptive statistics, data type inspection, missing value detection and duplicate identification.

**Duplicate Removal:** Duplicate employee records were identified and removed using the Pandas drop_duplicates() function.

**Handling Missing Values:** Missing numerical values were replaced using median imputation. Missing categorical values were replaced using mode imputation.

**Incorrect Data Correction:** Invalid ages, negative salaries and attendance percentages exceeding 100 were identified and replaced with appropriate median values.

**Data Standardization:** Categorical values were standardized by removing unnecessary spaces and correcting inconsistent capitalization.

**Data Type Conversion:** Numerical attributes were converted into suitable numerical data types, and joining dates were converted into datetime format.

### 6. Data Validation

The cleaned dataset was validated by checking missing values, duplicate records, unique employee IDs, salary validity, performance rating ranges, attendance percentages and consistency between employee age and experience.

### 7. Data Visualization

The following visualizations were generated to understand the cleaned dataset:

- Employee distribution by department
- Employee attrition distribution
- Monthly salary distribution

### 8. Results

| Parameter | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total records | 510 | 500 |
| Total attributes | 12 | 12 |
| Missing values | 30 | 0 |
| Duplicate records | 10 | 0 |
| Invalid ages | 1 | 0 |
| Invalid salaries | 1 | 0 |
| Invalid attendance values | 1 | 0 |

The cleaned dataset contains 500 unique employee records with standardized formats and no remaining missing or duplicate values, subject to successful execution of the validation checks.

### 9. Deliverables

- Original HR dataset
- Cleaned HR dataset in CSV and Excel formats
- Documented Jupyter Notebook
- Data cleaning summary
- Data visualizations
- Internship task report

### 10. Conclusion

The HR Data Collection and Preparation task demonstrates the importance of data quality in HR analytics. Through systematic cleaning, standardization and validation, the simulated dataset was transformed into a structured format suitable for further exploratory data analysis, employee performance evaluation and attrition analysis.

The task provided practical experience in Python-based data preparation and reproducible data cleaning techniques.
