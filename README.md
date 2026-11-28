# Retail Sales Data Cleaning and Validation (Google Sheets)

> **Note:** All data in this project is fictional. It was created as a sample dataset for practice and contains no real customer or business information.

## About this project
This project shows how I clean, validate, and organize data in Google Sheets. I started from a fictional retail sales dataset (300 orders, 10 columns) that contained common data problems, then cleaned it, added validation rules, and documented my work.

**Live sheet (view only):** (https://docs.google.com/spreadsheets/d/1yCo_eBKp4A6phQzgeTu_Q98hRhR-jNwOv_HURzly_gc/edit?usp=sharing)

## What I did

### Cleaning
- Removed 2 duplicate rows
- Removed extra spaces in 2 cells
- Standardized inconsistent city spelling (5 cities)
- Filled 2 blank Payment_Method cells with "Unknown"
- Highlighted 2 blank Quantity cells and left them empty, because the true value is unknown

### Validation rules
- City: dropdown (Abuja, Ibadan, Kano, Lagos, Port Harcourt)
- Payment_Method: dropdown (Bank Transfer, Card, Mobile Money, Cash, Unknown)
- Quantity: number from 1 to 100
- Invalid entries are rejected

### Sheet setup
- Frozen header row, filter, and automatic highlighting of blank cells
- Calculated columns: Total_Sales (=IF(H2="","",G2*H2)) and Month (=MONTH(B2))

### Summary
- Total orders: 300
- Total revenue: ₦4,144,500
- Ibadan had the highest revenue of the five cities
- Bank Transfer was the most used payment method
- 2 orders have a missing quantity and are excluded from revenue totals

## Sheet tabs
- **Raw Data:** the original dataset, untouched
- **Clean Data:** the cleaned version
- **Analysis:** summary numbers
- **Notes:** my cleaning log and documentation

## Files in this repository
- Retail sales data entry cleaning and validation.xlsx : the Excel copy of the Google Sheet
- Screenshots of the cleaned data, dropdown validation, a rejected entry, and the Analysis tab
