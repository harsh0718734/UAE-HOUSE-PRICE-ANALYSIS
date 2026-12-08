# UAE House Price Analysis

## About the Project
This project focuses on analysing the UAE real estate property market to understand how property prices vary across different cities, districts, and property types.

Using Python, I explored a real-world UAE property listings dataset containing details on property names, cities, districts, property types, property prices, area sizes, bedrooms, and bathrooms across 24 analytical questions.

The main objective was to clean the dataset, identify meaningful pricing patterns, and understand real estate market trends through Exploratory Data Analysis (EDA) and data visualisations.

## Dataset Information
* **Dataset:** UAE Real Estate Property Listings Data
* **Domain:** Real Estate / Property Market
* **Analysis Type:** Exploratory Data Analysis (EDA)
* **Key Features:** Property Name, City, District, Property Type, Property Price, Area, Bedrooms, Bathrooms

## Tools & Technologies
* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

## Data Cleaning & Preparation
Before performing the analysis, I carried out the following data preparation steps:
* Loaded the dataset using Pandas.
* Inspected the first and last records.
* Examined missing values and column information across the dataset.
* Standardised column names by removing extra spaces and formatting headers consistently.
* Removed duplicate property records.
* Converted Area and Price columns into appropriate numeric data types.
* Examined the dataset structure and statistical summary.

## Exploratory Data Analysis (24 Questions)
I explored different aspects of the UAE real estate market through 24 analytical questions:

### 1. Property Price Analysis
* Identified the cheapest and most expensive property listings in the dataset.
* Compared average property prices across different property types.
* Analysed bedroom-wise average property prices to evaluate layout valuation.
* Analysed bathroom-wise average property prices across property listings.

### 2. City & District Analysis
* Compared average property prices across major UAE cities.
* Identified cities with the highest and lowest average property areas.
* Analysed the cheapest and most expensive residential districts.
* Identified the top 10 most expensive and top 10 cheapest districts.
* Compared the top 3 most expensive and top 3 cheapest UAE cities.

### 3. Property Features Analysis
* Studied the relationship between property area and property price.
* Compared bedroom distributions across cities and property types.
* Compared bathroom distributions across cities and property types.
* Analysed average property area across different property types and cities.
* Examined property classification categories and their impact on pricing.

### 4. Additional Market Trends & Distributions
* Compared property prices across different property classifications.
* Analysed property listing counts grouped by property type and city.
* Identified the top 3 most expensive and top 3 cheapest property types.
* Created a multi-variable correlation heatmap to understand relationships between numerical features (Property Price, Area, Bedrooms, and Bathrooms).

## Project Visualisations & Analysis

### 1. City-wise Average Property Price
![City-wise Average Property Price](visualizations/city_vs_price.png)

This chart compares average property prices across different cities in the UAE. It helps identify which cities command higher property prices and which cities are relatively more affordable.

### 2. Property Type vs Price
![Property Type vs Price](visualizations/b_type_vs_price.png)

This chart compares property prices across different property types in various cities. It helps understand how property categories influence pricing and how values vary between cities.

### 3. City-wise Average Property Area
![City-wise Average Property Area](visualizations/city_vs_area.png)

This chart compares average property areas across different cities and property types. It helps identify differences in property sizes across the UAE real estate market.

### 4. Bedroom Distribution Across Cities
![Bedroom Distribution](visualizations/bedroom_distribution.png)

This chart compares bedroom distributions across different cities and property types. It helps understand how the number of bedrooms varies between locations and property categories.

### 5. Bathroom Distribution Across Cities
![Bathroom Distribution](visualizations/bathroom_distribution.png)

This chart compares bathroom distributions across different cities and property types. It provides an overview of how bathroom counts differ across property categories and locations.

### 6. Property Area Distribution
![Property Area Distribution](visualizations/area_distribution.png)

This chart compares property area spreads across different property types and cities. It helps identify variations in property sizes and understand the distribution of available listings.

### 7. Correlation Heatmap
![Correlation Heatmap](visualizations/correlation_heatmap.png)

This heatmap shows the correlation between numerical features such as property price, area, bedrooms, and bathrooms. It helps identify positive and negative relationships between these variables.

### 8. Property Count by Type and City
![Property Count](visualizations/count_plot.png)

This chart compares the number of property listings across different property types and cities. It helps identify which property categories have more listings in different locations.

### 9. Area vs Price Scatter Plot
![Area vs Price](visualizations/scatter_plot.png)

This scatter plot compares property area with property price across different cities. It helps understand how property prices scale with property size and identify pricing patterns across locations.

## Key Learnings
Through this project, I gained practical experience in:
* Working with a real-world UAE real estate dataset.
* Cleaning and preparing data using Pandas.
* Applying GroupBy operations and statistical aggregations (mean, median, minimum, and maximum).
* Performing Exploratory Data Analysis (EDA) across 24 business questions.
* Comparing property prices and features across cities and districts.
* Creating clear visualisations using Matplotlib and Seaborn.
* Presenting analytical findings in a structured manner.

## Conclusion
This project provided practical experience in analysing UAE property listings and exploring the factors affecting house prices across different cities, districts, and property types.

By working through 24 analytical questions, I explored property prices, area sizes, bedroom and bathroom counts, and feature correlations—strengthening my Python, Pandas, and data visualisation skills while building a strong foundation in Exploratory Data Analysis.
