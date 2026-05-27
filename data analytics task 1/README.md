# Superstore Sales - Data Wrangling (Task 1)

This repository contains my deliverables for Task 1 (Data Immersion & Wrangling) of the Data Analytics internship at ApexPlanet. The task involves loading, checking, cleaning, and transforming the raw Superstore Sales dataset.

## Repository Contents
* `superstore.csv` - The raw transaction dataset (Latin-1 encoding).
* `superstore_cleaned.csv` - The final cleaned data (9,994 rows, 27 columns).
* `superstore_cleaned.xlsx` - Cleaned data in Excel format with formatted columns.
* `data_dictionary.xlsx` - Excel file explaining the 21 columns of the raw dataset.
* `cleaning_script.ipynb` - Jupyter Notebook showing the step-by-step cleaning process.

## Data Issues Found & Fixed
1. **Date parsing issues:** Some dates used dashes (e.g. `11-08-2016`) while others used slashes (e.g. `6/16/2016`). I used `pd.to_datetime(..., format='mixed')` to parse them all cleanly without generating nulls.
2. **Trailing/leading spaces:** Stripped whitespace from all text/string columns to avoid matching issues in dashboard filters.
3. **Casing consistency:** Standardized `Category` and `Sub-Category` to Title Case.
4. **Missing Postal Codes:** Added fallback logic to fill any missing postal codes with the median postal code.

## Engineered Columns
* `Shipping Days` - The days between order date and ship date.
* `Order Year` - Calendar year of the order.
* `Order Month` - Month number (1 to 12).
* `Order Month Name` - Name of the month (e.g. January).
* `Profit Margin (%)` - Net profit margin percentage (`Profit / Sales * 100`), rounded to 2 decimals.
* `Revenue Band` - Categorized Sales as 'Low' (<100), 'Medium' (100-500), or 'High' (>500).

## How to Run
1. Make sure you have python, pandas, and openpyxl installed:
   ```bash
   pip install pandas openpyxl notebook
   ```
2. Open Jupyter Notebook in this directory:
   ```bash
   jupyter notebook
   ```
3. Open `cleaning_script.ipynb` and run all cells.
