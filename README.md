# FIFA Player Analytics Project 

## Overview
A data cleaning and visualization project using FIFA player data.

## Tools Used
- SQL (SQLite) — data cleaning
- Power BI — dashboard and visualizations
- GitHub — version control

## Data Cleaning Steps
1. Removed redundant index column
2. Standardized Duration column into contract_start, contract_end and player_status
3. Renamed columns with special characters
4. Dropped irrelevant URL columns
5. Added position_category column
6. Flagged zero value players

## Dashboard Visuals
- Top 10 Players by Overall Rating
- Player Status Donut Chart
- Avg Wage by Position
- Value vs Rating Scatter Plot
- Age Distribution Histogram

## Files
- `fifa_cleaned_data.csv` — cleaned dataset
- `fifa analytics dashboard.pbix` — Power BI dashboard
