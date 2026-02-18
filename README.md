### Project Overview
This project focuses on cleaning and transforming a messy FIFA 21 dataset using Microsoft Excel and Power Query.
Source: Kaggle
Dataset size: ~3,800+ rows, 26 selected columns
Tool Used: Microsoft Excel (Power Query + Data Modeling)
The objective was to standardize inconsistent data formats, handle missing values, and prepare the dataset for analysis and reporting.

# Data Quality Issues Identified
The raw dataset contained multiple inconsistencies:
Duplicate player names
Monetary values stored as text (e.g., "€2.5M", "€500K")
Height stored in mixed units (cm & feet/inches)
Weight stored in mixed units (kg & lbs)
Dates stored in inconsistent formats
Missing values in key performance columns
Non-clickable URLs for player profiles

# Cleaning Steps
Power Query was used to automate and structure the cleaning workflow.

✔ Data Standardization
Removed duplicate records
Trimmed whitespace and standardized text formatting
Converted monetary values (M/K) into numeric format
Converted all heights into centimeters
Converted all weights into kilograms
Standardized date formats
Created clickable hyperlinks for player profile URLs

✔ Missing Value Treatment
Imputed average values for performance metrics:
Attacking
Crossing
Finishing
Overall Rating

✔ Data Consistency
Ensured numeric data types for analysis-ready columns
Applied formatting rules for clarity

# Why Power Query?
Power Query was chosen because:
It enables scalable and repeatable transformations
It reduces manual formula dependency
It creates a structured data-cleaning workflow
It supports automated refresh for new data inputs
This approach ensured that the dataset remains reproducible and maintainable.

# Outcome
The final dataset is:
Fully standardized
Free from duplicate records
Converted into consistent units
Analysis-ready for dashboard creation and statistical evaluation

# Skills Demonstrated
DataCleaning & Transformation
Power Query Automation
Handling Mixed Units & Text-Based Numeric Fields
Missing Value Treatment
Data Standardization & Formatting
Excel-Based Data Preparation for Analytics 