# Anime Recommendations Database Analysis

This repository contains a Jupyter Notebook for analyzing the Anime Recommendations Database from Kaggle. The notebook performs data cleaning, exploration, and visualization of anime data including titles, genres, ratings, and popularity metrics.

## Features

- **Data Acquisition**: Downloads the dataset directly from Kaggle using the kagglehub library
- **Data Cleaning**: Handles missing values in genre, rating, and type columns
- **Exploratory Analysis**: Examines distributions of anime types, genres, ratings, and episode counts
- **Visualizations**: Creates bar charts and box plots to understand data patterns
- **Genre Analysis**: Breaks down and counts all individual genres in the dataset

## Dataset Information

The dataset contains information about 12,294 anime titles with the following columns:
- `anime_id`: Unique identifier for each anime
- `name`: Title of the anime
- `genre`: Classification categories
- `type`: Format (TV, Movie, OVA, etc.)
- `episodes`: Number of episodes
- `rating`: Average user rating
- `members`: Number of community members who added this anime to their list

## Key Insights

- The dataset includes anime with ratings from 1.67 to 10.0
- Episode counts range from 1 to 1,818 episodes
- Comedy is the most common genre (4,645 occurrences)
- TV shows represent the largest category (3,787 entries)
- The analysis identifies top-rated anime (rating ≥ 9) and examines their characteristics

## Requirements

- Python 3.x
- pandas
- numpy
- kagglehub
- matplotlib

## Usage

Run the notebook cells sequentially to:
1. Download the dataset
2. Perform data cleaning and preprocessing
3. Explore various aspects of the anime database
4. Generate visualizations and insights

This analysis provides valuable insights for anime enthusiasts, recommendation system developers, and data analysts interested in entertainment media patterns.
