project overview:
This project analyzes the Netflix Movies and TV Shows dataset, performing complete data cleaning, transformation, and exploratory data analysis (EDA) to discover content trends, 
understand movie durations, TV show seasons, and identify top countries producing content.

Project goal:
Clean and preprocess Netflix dataset (handle missing values, duplicates, and inconsistent text)
Convert runtime and season columns into numeric format for analysis
Explore yearly trends for Movies and TV Shows
Analyze global distribution of Netflix content
Identify top content-producing countries
Create visualizations for better insight interpretation


Columns Included:
show_id
type (Movie / TV Show)
title
director
cast
country
date_added
release_year
rating
duration
listed_in
description

Data Cleaning
Handled missing values using mean, mode, forward/backward fill.
Cleaned text fields (strip, replace, lowercase).
Converted movie durations ("90 min" → 90) and TV show seasons ("2 Seasons" → 2).
Removed duplicates and standardized date formats.


Created high-quality Matplotlib charts:
Line charts comparing movie vs TV show trends
Histograms of durations & seasons
Bar charts of top content-producing countries
Horizontal bar plots for readability
