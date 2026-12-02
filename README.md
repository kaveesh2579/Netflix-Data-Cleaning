# Netflix-Data-Cleaning
## Project Overview
This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset using Python and Pandas. The objective is to identify and handle missing values, check duplicate records, correct data types, and standardize inconsistent values to improve data quality.

## Dataset Information
- **Dataset:** Netflix Movies and TV Shows
- **Source:** [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original Records:** 8,807
- **Columns:** 12
- **Tools Used:** Python, Pandas, Google Colab

## Project Objectives
1. Identify missing values in the dataset.
2. Detect and remove duplicate records if present.
3. Correct incorrect data types.
4. Standardize inconsistent text values.
5. Export the cleaned dataset for further analysis.

## Data Cleaning Process

### 1. Missing Values
Missing values were identified in the following columns:
- Director: 2,634
- Cast: 825
- Country: 831
- Date Added: 10
- Rating: 4
- Duration: 3

**Actions taken:**
- Replaced missing director, cast, country, and rating values with `Unknown`.
- Investigated missing duration values and recovered three duration values that were incorrectly stored in the rating column.
- Kept the 10 unavailable dates as missing rather than inventing values.

### 2. Duplicate Records
- Checked the dataset for duplicate records.
- No duplicate records were found.
- All 8,807 records were retained.

### 3. Data Type Correction
- Converted the `date_added` column from object to datetime format.
- Kept `release_year` as an integer.
- Retained `duration` as text because it contains both movie durations (minutes) and TV show durations (seasons).

### 4. Standardization
- Removed unnecessary leading and trailing spaces from text columns.
- Standardized content types into `Movie` and `TV Show`.
- Maintained consistent missing-value labels.

## Final Results

| Metric | Result |
|---|---:|
| Original Records | 8,807 |
| Final Records | 8,807 |
| Total Columns | 12 |
| Duplicate Records | 0 |
| Missing Dates | 10 |
| Other Missing Values | 0 |

## Files Included
- `netflix_titles.csv` – Original dataset.
- `netflix_cleaned.csv` – Cleaned dataset.
- `Netflix_Data_Cleaning.ipynb` – Python notebook containing the cleaning process.
- `README.md` – Project documentation.

## Technologies Used
- Python
- Pandas
- Google Colab
- GitHub

## Conclusion
The Netflix dataset was successfully cleaned using Python and Pandas. Missing values were handled, misplaced duration values were corrected, duplicate records were checked, data types were converted, and inconsistent text formatting was standardized.

The final dataset contains 8,807 records and 12 columns and is ready for further exploratory data analysis and visualization.

## Author
**Kaveesh Vashisth**

Data Analytics Project | Python | Pandas
