# Netflix Movies and TV Shows Dataset 

This repository contains a cleaned version of the Netflix dataset used for data analysis.  
The dataset was prepared and cleaned manually in Excel using efficient data-cleaning techniques.

---
# Source


 https://www.kaggle.com/datasets/shivamb/netflix-shows

 
# Data Cleaning Process

## Step 1: Remove Blank Rows 
- Selected all cells → F5 & Special & Blanks & OK
- Deleted all blank rows quickly  
 Used filters for a safer approach when needed.

## Step 2: Fix Text Using Flash Fill
- Used Flash Fill (Ctrl & E) instead of formulas to fix inconsistent text.
- Standardized:
  - Names and capitalization
  - Phone numbers and extracted text

## Step 3: Remove Duplicates
- Applied Data → Remove Duplicates
- Ensured “My data has headers” was checked

## Step 4: Handle Errors and Blank Numeric Cells
- Used Find (#N/A) &→ Select All & Delete to clear error values

## Step 5: Freeze Panes
- Applied View & Freeze Panes & Freeze Top Row to keep headers visible while scrolling

---

## Final Dataset Details
- File name: `Netflix_movies_and_tv_shows_FINAL.csv`  
- Rows: 7,787  
- Columns: 12  
- Duplicates: Removed  
- Missing values: Handled using “Unknown” or “Not Available”

---

## About
This dataset was cleaned and prepared by Jay Shankar Giri,  
BCA student at New Horizon College, Bengaluru,  
for use in a data analysis project.

