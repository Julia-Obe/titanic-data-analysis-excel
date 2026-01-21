# Titanic Dataset – Excel Data Analysis

## Objective
Practice data acquisition, cleaning, and analysis using Microsoft Excel.

## Dataset Source
Kaggle Titanic Dataset

## Tools Used
- Microsoft Excel
- Pivot Tables

## Steps Performed
1. Loaded raw dataset into Excel
2. Cleaned missing Age values using median
3. Standardized text columns (Sex, Embarked)
4. Removed duplicates using unique PassengerId
5. Created Pivot Tables for survival analysis:
   - Survival rate by Gender
   - Survival rate by Passenger Class
   - Survival rate by Age (grouped in 10-year bins)

## Key Observations
- Females had higher survival rates than males
- First-class passengers had higher survival rates
- Survival varied by age, with children and young adults surviving at higher rates

## Notes
- Used `Age_Cleaned` column to handle missing values
- Pivot Tables formatted as percentages with 0 decimal place
- Documented every cleaning step for transparency

## File
- `titanic_excel_analysis.xlsx` contains:
  - Raw data
  - Cleaned data
  - Pivot table
  - Notes
  - Pivot tables
  - Notes sheet documenting cleaning and analysis
