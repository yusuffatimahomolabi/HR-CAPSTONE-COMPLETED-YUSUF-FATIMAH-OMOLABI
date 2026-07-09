# HR-CAPSTONE-COMPLETED-YUSUF-FATIMAH-OMOLABI
HR Dataset Cleaning and Analysis (Excel)
This project involves cleaning and analyzing an HR dataset containing 157 employee records. The dataset is organized into three worksheets:

## Sheet 1: Raw Data
### The raw data contains the following columns:
Employee ID

First Name

Last Name

Department Code

Department Name

Hire Date

Salary

Employment Status


## Sheet 2: Department Lookup
### This lookup table contains:

Department Code

Department Name

## Sheet 3: Performance Lookup
### This lookup table contains:

Minimum Score

Maximum Score

Performance Band

Bonus Percentage

## Data Cleaning Process
### The following data cleaning steps were performed:

Reviewed the entire dataset and identified 7 duplicate records, which were removed, leaving 150 unique records.
Performed a spell check to correct text inconsistencies.

Sorted the Employee ID column in ascending order (A–Z).

Created a Full Name column by combining the First Name and Last Name columns, then pasted the results as values.
Checked all columns for blank cells and removed unnecessary spaces.

Formatted the Hire Date column as Short Date, reviewed all entries, and corrected any errors or missing values.

Checked the Salary column for missing values and replaced blanks with the average salary of the available records.
Data Transformation

## The following calculated columns were added:
### Performance Band
Created a Performance Band column using the IFS function based on employee performance scores.

### Years of Service
Created a Years of Service column using the formula:
=DATEDIF(Hire_Date, TODAY(), "Y"
This calculates the number of complete years each employee has worked.

### Performance Score Percentage
Created a Performance Score Percentage column using:
=Performance_Score/100

### Bonus Eligibility Amount
Created a Bonus Eligibility Amount column using the IFS function to calculate employee bonuses based on their performance band and the bonus percentage defined in the Performance Lookup table.


## Skills Demonstrated

Data Cleaning

Duplicate Removal

Data Validation

Data Formatting

Excel Functions (IFS, DATEDIF)
Lookup Tables

Data Transformation

Basic HR Data Analysis

# Recommendations

## Implement Data Validation
Use Excel Data Validation to restrict entries for fields such as Department Code, Employment Status, and Performance Score. This minimizes data entry errors and improves data consistency.

## Automate Department Mapping
Replace manually entered department names with lookup functions (such as XLOOKUP or VLOOKUP) linked to the Department Lookup sheet to ensure consistency and simplify updates.

## Standardize Data Entry
Establish standardized naming conventions for employee names, department names, and employment statuses to reduce inconsistencies across the dataset.

## Perform Regular Data Quality Checks
Schedule periodic reviews to identify duplicate records, missing values, formatting issues, and invalid entries before analysis is performed.

## Create Interactive Dashboards
Develop Excel dashboards using PivotTables, PivotCharts, and Slicers to visualize workforce metrics such as employee distribution, salary trends, years of service, and performance bands.

## Enhance Performance Analysis
Expand the analysis by examining relationships between employee performance, salary, years of service, and bonus eligibility to support HR decision-making.

## Protect Critical Worksheets
Lock formulas and protect lookup tables to prevent accidental modification of calculations and reference data.

## Document Data Cleaning Procedures
Maintain clear documentation of all cleaning and transformation steps to improve transparency, reproducibility, and collaboration with other analysts.

## Automate Repetitive Tasks
Consider using Power Query or Excel Macros to automate data cleaning and transformation processes, reducing manual effort and improving efficiency.

## Monitor HR Metrics Over Time
Track key performance indicators (KPIs) such as average salary, employee retention, departmental performance, bonus distribution, and years of service to support strategic workforce planning.

### These recommendations demonstrate best practices in data management and show how the cleaned dataset can be leveraged for more accurate analysis and informed HR decision-making.
