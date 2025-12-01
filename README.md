# Restaurant Data Analysis and Prediction

## Overview

This project involves the exploration, cleaning, and analysis of a global restaurant dataset. The primary goal is to understand key factors influencing restaurant success, such as location, cost, and cuisine, and to build a predictive model for restaurant ratings or a similar metric.

The analysis is performed using Python in a Jupyter Notebook environment.

## Dataset

The project utilizes a dataset containing information about restaurants.

### Key Data Columns
The dataset includes the following features:

* **Restaurant ID** and **Restaurant Name**
* **Country Code**, **City**, and **Address**
* **Cuisines**
* **Average Cost for two**
* **Price range** (an integer categorical value)
* **Aggregate rating**, **Rating color**, and **Rating text**
* **Votes**

## Analysis and Key Findings

The notebook performs several key analysis steps:

1.  **Data Exploration and Cleaning:** Initial data inspection, checking data types (e.g., converting 'Country Code' to categorical), and handling missing values (e.g., in the 'Cuisines' column).
2.  **Price Range Distribution:** The most common price range among all restaurants is **1**.
3.  **Geospatial Analysis:** Visualization of the **Distribution of Restaurants Across Cities** is performed to understand the geographical spread of the data.
4.  **Cuisine Analysis:** Analysis is performed to **Identify Top-Rated Cuisines** based on aggregate ratings.
5.  **Feature Engineering:** New features are created, such as counting the number of cuisines offered (`Num_Cuisines`) and calculating the length of the Locality and Address strings.

## Predictive Modeling

A **Linear Regression** model was applied to the dataset, likely to predict a target variable such as the `Aggregate rating`. The model's performance metrics were calculated, yielding the following results:

* **Mean Squared Error (MSE):** *[Value from original notebook, but not visible in provided snippets]*
* **R-squared Score:** *[Value from original notebook, but not visible in provided snippets]*

## Setup and Dependencies

To run this analysis, you will need a Python environment with the following libraries:

* `pandas` (for data manipulation)
* `matplotlib.pyplot` (for plotting)
* `seaborn` (for statistical data visualization)
* `sklearn` (for machine learning models and metrics, including `LinearRegression`, `train_test_split`, `mean_squared_error`, and `r2_score`)

