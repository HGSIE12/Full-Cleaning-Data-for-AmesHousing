# Ames Housing Capstone Report

## Introduction

This project analyzes the Ames Housing dataset as part of a machine learning foundations capstone. The dataset contains residential property sales in Ames, Iowa, and includes a mixture of numerical and categorical variables such as lot size, neighborhood, quality, garage information, basement area, and final sale price.

The main purpose of the project was to build a complete data analysis pipeline in Python using Jupyter Notebooks. The work was divided into three required phases: cleaning the raw data, engineering more useful features, and performing exploratory data analysis supported by simple mathematical calculations.

The questions guiding the project were:

- What data quality problems exist in the raw housing dataset?
- Which variables appear to have the strongest relationship with sale price?
- Can new engineered variables improve the usefulness of the dataset?
- Which neighborhoods and house characteristics are associated with higher or lower prices?

The Ames Housing dataset was a strong choice for this capstone because it contains enough rows, enough categorical diversity, and enough real-world messiness to practice the full workflow from raw data to insights.

## Dataset Overview

The original dataset was stored in `data/raw/AmesHousing.csv`. After processing, the cleaned dataset contained `2,929` rows and `64` columns, while the feature-engineered dataset contained `2,929` rows and `87` columns.

The target variable for the project is `saleprice`. Basic descriptive statistics from the cleaned dataset show:

- Mean sale price: `180,786.26`
- Median sale price: `160,000`
- Standard deviation: about `79,885`

These numbers already suggest a wide spread in house prices, which makes the dataset useful for studying variation in residential value.

## Cleaning Summary

The first phase focused on transforming the raw dataset into a reliable cleaned table that could support analysis. Several issues were identified and addressed.

### 1. Column naming and structure

The original dataset used mixed naming styles and included identifier-like fields. Column names were standardized to lowercase snake_case to make the dataset easier to work with programmatically. Identifier or administrative columns that did not represent property characteristics were dropped because they added little analytical value and could introduce noise.

### 2. Data type corrections

Some columns needed type correction so they could be treated properly during analysis. Categorical codes were converted to string-like categories where appropriate, while year-related fields were normalized into numeric year values. This step prevented incorrect mathematical operations on columns that should behave as categories.

### 3. Missing values

Missing values were one of the main data quality issues. Some columns, especially garage- and basement-related fields, had null values that often meant the house simply did not have that feature. In those cases, the missing values were filled with meaningful category values such as `None`. Columns with extremely high missingness were dropped, while the remaining missing values were imputed using either the median for numerical variables or the mode for categorical variables.

### 4. Outliers

Outliers were detected using the IQR method. Instead of dropping records completely, extreme numeric values were clipped to calculated bounds. This decision preserved as much data as possible while reducing the effect of unrealistic extremes on charts and summary statistics.

### 5. Duplicates and constant columns

Duplicate rows were removed, and columns with no variance were dropped because they do not contribute useful information. This helped simplify the dataset and reduced unnecessary noise in later stages.

Overall, the cleaning phase produced a dataset that was more consistent, more complete, and easier to analyze. It also created a reusable cleaning pipeline through the `clean_data()` function, which supports reproducibility.

## Feature Engineering Summary

The second phase focused on making the cleaned dataset more informative by creating transformed and derived variables.

### 1. Encoding categorical variables

Selected categorical variables were one-hot encoded so they could be represented numerically without imposing an artificial ranking. This was particularly useful for variables such as neighborhood and house style. In addition, quality-based variables were ordinal encoded to preserve their natural order.

### 2. Scaling

Important numerical features such as `gr_liv_area`, `total_bsmt_sf`, and `garage_area` were standardized using `StandardScaler`. This makes features more comparable and is especially useful for any future machine learning step.

### 3. New features

Several new variables were created:

- `total_sf`: a combined measure of above-ground living area and basement area
- `sf_per_room`: a measure of interior space relative to room count
- `living_garage_interaction`: an interaction feature combining living area and garage area
- `log_gr_liv_area`: a transformed version of living area to reduce skewness
- `gr_liv_area_bin`: a binned category version of living area

These engineered features were designed to represent housing size, spatial efficiency, and combined functional space more clearly than the raw columns alone.

### 4. Correlation reduction

One highly correlated feature was removed to reduce redundancy and potential multicollinearity. This step made the engineered dataset more compact without losing much information.

## Exploratory Data Analysis

The third phase used charts and grouped statistics to discover patterns in the cleaned data.

### Distribution of prices and size variables

Histograms and KDE plots showed that `saleprice` is right-skewed. Most houses are concentrated in the moderate price range, while a smaller number of expensive properties create a long upper tail. Similar behavior was visible in some size-related variables, which supports the decision to use transformation and outlier treatment.

### Relationships with sale price

The correlation analysis showed that the strongest positive numerical relationships with `saleprice` were:

- `gr_liv_area`: `0.710`
- `garage_cars`: `0.654`
- `garage_area`: `0.645`
- `total_bsmt_sf`: `0.644`
- `1st_flr_sf`: `0.636`

These results suggest that house size and garage capacity are among the most influential drivers of price in this dataset. The findings are consistent with domain expectations: larger homes with more usable area and stronger garage capacity tend to sell for more.

![Top Numerical Correlations with Sale Price](images/top_correlations_heatmap.png)

### Neighborhood differences

Grouped summaries of average sale price by neighborhood revealed strong geographic variation. The neighborhoods with the highest average prices were:

- `Noridge`
- `Nridght`
- `Timber`
- `Somerst`
- `Crawfor`

The lowest average prices were found in:

- `Idotrr`
- `Oldtown`
- `Brkside`
- `Edwards`
- `Sawyer`

This indicates that location is one of the clearest categorical drivers of house value. The boxplots support this conclusion visually by showing clear shifts in the price distributions across neighborhoods and house styles.

![Sale Price by Neighborhood](images/saleprice_by_neighborhood.png)

### Group comparisons and chart interpretation

The grouped boxplots and scatter plots showed that higher-quality or larger homes generally cluster at higher price levels. The scatter plot also helped demonstrate that the relationship between living area and sale price is positive, although not perfectly linear. Some spread remains, which means house price is influenced by multiple factors rather than a single variable.

## Math Basics Summary

The final notebook connected the data analysis work with simple mathematical reasoning.

- The mean sale price was calculated manually with NumPy as `180,786.26`.
- The standard deviation was calculated as approximately `79,884.93`.
- Manual z-score standardization produced the same first values as `StandardScaler`, confirming that the transformation was applied correctly.
- Cosine similarity between the highest-priced and lowest-priced records was calculated as `0.9908` after safely handling numeric conversion and missing values.
- A simple probability estimate showed that the probability of a high-quality property selling above the mean price was `0.82`, which supports the idea that quality is strongly associated with higher value.

## Key Findings

The three most important findings from the project are:

1. **Living space is the strongest numeric price driver.** Gross living area had the highest positive correlation with sale price, showing that larger homes generally command higher prices.
2. **Neighborhood matters a lot.** Average sale prices differ substantially across neighborhoods, with premium areas such as `Noridge` and `Nridght` standing far above lower-priced areas such as `Idotrr` and `Oldtown`.
3. **Feature engineering improves interpretability.** Variables such as `total_sf`, `sf_per_room`, and interaction terms capture aspects of property usefulness that are not fully represented by any single raw feature.

## Best Chart to Highlight

If one visual highlight were selected for a non-technical audience, the strongest choice would be the combination of:

- the correlation heatmap for showing the strongest numerical drivers of sale price, and
- the neighborhood boxplot for showing how location changes the full distribution of prices.

Together, these plots communicate both the structural factors and the location effects behind house prices.

## What I Would Do Next

If the project were extended, the next steps would be:

1. Build a predictive regression model using the engineered dataset.
2. Improve feature selection by testing additional transformations and interaction terms.
3. Refine transformed features further, especially where scaling and log-based transformations interact.
4. Add more formal validation checks and possibly compare multiple modeling approaches.

## Conclusion

This capstone successfully built a full data analysis pipeline around the Ames Housing dataset. The project cleaned a real-world dataset, created meaningful new variables, explored the key drivers of house prices, and supported the analysis with basic mathematical calculations.

The final results show that size, garage-related capacity, and neighborhood are especially important factors in housing prices. More broadly, the project demonstrates how structured cleaning, thoughtful feature engineering, and clear visual analysis can turn raw data into useful business insight.
