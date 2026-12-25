# Netflix Content Analysis

## Project Overview
This project performs an end-to-end analysis of the Netflix Movies & TV Shows dataset from Kaggle.  
The analysis focuses on content growth over time, genre composition, rating distribution, duration patterns, and country-wise content contribution.

## Objectives
- To analyze Netflix content growth by examining the number of titles added each year
- To compare rating distribution between Movies and TV Shows
- To examine average content duration
- To identify top content-producing countries and their contribution patterns

## Dataset Information
**Source:** Netflix Titles Dataset (Kaggle)  
- Total Records: 8,807  
- Total Columns: 12  

**Key Features:**
- `show_id`, `type`, `title`, `director`, `cast`, `country`
- `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

**Missing Values:**
- director: 2,634
- cast: 825
- country: 831
- date_added: 10
- rating: 4
- duration: 3

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- VS Code

## Key Insights
- Movies dominate Netflix’s content library compared to TV Shows
- Significant growth in content addition after 2015
- United States and India are among the top content-producing countries
- Most movies fall within the 80–120 minute duration range
- Drama and International genres show the strongest presence
- Content type distribution (Movies vs TV Shows) varies noticeably across countries

## Project Structure
01-netflix-content-analysis/ 
├── data/
├── images/ 
├── scripts/ 
├── notes.md 
├── requirements.txt 
└── README.md

**Workflow Summary:**
- **01:** Data loading and initial inspection
- **02:** Data cleaning (missing values, duplicates, date conversion, standardization)
- **03:** Foundational visualizations
- **04:** Content growth, rating, duration, and release year analysis
- **05:** Genre dominance and content composition
- **06:** Country-wise analysis (Top 10 countries + Movies vs TV Shows)

## Skills Demonstrated
- Data cleaning and preprocessing
- Handling missing and inconsistent data
- Date-time conversion and feature engineering
- Data aggregation using `groupby()`
- Exploding multi-value categorical columns
- Data visualization for insight generation
- Structured project documentation with Git

## Author
**Bhola Bahadur Basnet**  
Python Data Analyst | Data Cleaning, EDA & Visualization