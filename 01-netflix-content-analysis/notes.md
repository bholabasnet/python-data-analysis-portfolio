# Netflix Content Analysis - Project Notes

## 01 – Data Loading
- Loaded the Netflix Movies & TV Shows dataset from Kaggle using Pandas
- Explored dataset structure, columns, and data types
- Identified missing values across multiple columns
- Set up and used a Python virtual environment

## 02 – Data Cleaning
**Objectives:**
- Identify and handle missing values
- Remove duplicates
- Clean categorical columns
- Prepare duration and rating columns for analysis

**Steps Performed:**
- Checked missing values across all columns
- Filled missing text fields (`director`, `cast`, `country`) with "Unknown"
- Removed rows with missing `date_added`
- Removed duplicate records
- Standardized `type` and `country` columns
- Filled missing `rating` values with "Unknown"
- Split `duration` into:
  - `duration_value` (numeric)
  - `duration_unit` (min / Season(s))
- Saved the cleaned dataset as `netflix_titles_cleaned.csv`

**Key Learning:**
- Not all missing values should be dropped
- Categorical columns should preserve meaning
- Splitting mixed-format columns improves analysis
- Cleaning order matters

## 03 – Data Visualization (Matplotlib)
**Objectives:**
- Visualize content type distribution
- Analyze rating frequency
- Examine content growth over the years
- Study movie duration distribution

**Observations:**
- Movies are more common than TV Shows
- TV-MA is one of the most frequent ratings
- Significant growth in content after 2015
- Most movies fall between 80–120 minutes

## 04 – Content Growth Analysis
**Key Observations:**
- Significant spike in content addition around 2018–2019
- Movies were added in larger numbers than TV Shows in most years
- `release_year` and `date_added` represent different timelines
- Converted `date_added` to datetime and extracted `added_year`

**Result:**
Netflix’s content library showed rapid growth between 2016 and 2019, peaking around 2018–2019. Movies consistently outnumbered TV Shows.

## 05 – Genre & Content Composition Analysis
**Objectives:**
- Identify top genres on Netflix
- Compare Movies vs TV Shows by genre

**Key Findings:**
- Top genres: International Movies → Dramas → Comedies
- The `listed_in` column contained multiple genres per title
- Used `.str.split()` + `.explode()` to analyze individual genres

**Result:**
International Movies, Dramas, and Comedies dominate Netflix’s content library.

## 06 – Country-wise Analysis
**Objective:**
- Analyze country-wise content distribution

**Key Observations:**
- United States dominates content production
- Some countries produce mostly Movies rather than TV Shows
- Multi-country productions are common

**Result:**
Cleaner country-wise distribution insights and visualizations.