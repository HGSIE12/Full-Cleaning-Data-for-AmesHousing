# Ames Housing Data Analysis Pipeline

This project is an individual machine learning foundations capstone focused on building a complete data analysis pipeline in Python using Jupyter Notebooks. The work follows the required three-phase structure: data cleaning, feature engineering, and exploratory analysis with supporting math tasks.

The selected dataset is the **Ames Housing dataset**, which contains residential property sales from Ames, Iowa. The goal of the project is to clean a real-world dataset, create meaningful features, explore the drivers of house prices, and communicate findings in a short written report.

## Project Objectives

- Clean a messy real-world tabular dataset.
- Handle missing values, duplicates, data types, and outliers.
- Engineer useful features for downstream analysis.
- Visualize patterns related to house prices.
- Apply basic mathematical concepts such as standardization and probability.
- Summarize results in a clear report written for a non-technical audience.

## Dataset

- **Dataset:** Ames Housing
- **Original file:** `data/raw/AmesHousing.csv`
- **Cleaned file:** `data/cleaned/AmesHousing_cleaned.csv`
- **Feature-engineered file:** `data/cleaned/AmesHousing_features.csv`

After cleaning, the dataset contains:

- `2929` rows
- `64` columns in the cleaned dataset
- `87` columns in the feature-engineered dataset

## Tools and Libraries

This project uses:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Project Structure

```text
Final Project/
|-- data/
|   |-- raw/
|   |   |-- AmesHousing.csv
|   |-- cleaned/
|       |-- AmesHousing_cleaned.csv
|       |-- AmesHousing_features.csv
|-- notebooks/
|   |-- 01_cleaning.ipynb
|   |-- 02_features.ipynb
|   |-- 03_eda.ipynb
|   |-- 04_math.ipynb
|-- report/
|   |-- report.md
|-- requirements.txt
|-- README.md
```

## Workflow Overview

### 1. Data Cleaning

Notebook: `notebooks/01_cleaning.ipynb`

Main tasks completed:

- Loaded and explored the raw dataset.
- Standardized column names to lowercase snake_case.
- Dropped identifier and administrative columns that do not add analytical value.
- Corrected column types for categorical and year-based fields.
- Filled missing categorical values such as garage- and basement-related fields.
- Dropped columns with very high missingness.
- Imputed remaining missing values using mode or median depending on feature type.
- Detected outliers with the IQR method and clipped extreme values instead of deleting rows.
- Removed duplicate rows.
- Removed constant columns with no analytical variance.
- Saved the final cleaned dataset.

### 2. Feature Engineering

Notebook: `notebooks/02_features.ipynb`

Main tasks completed:

- One-hot encoded selected categorical variables.
- Ordinal-encoded quality-based features.
- Scaled numerical features with `StandardScaler`.
- Created `total_sf` as a total interior space feature.
- Created `sf_per_room` as a space-efficiency feature.
- Created `living_garage_interaction` to capture combined living and garage space.
- Applied log transformation to reduce skewness in selected variables.
- Binned living area into categories.
- Removed one highly correlated redundant feature.
- Saved the engineered dataset.

### 3. Exploratory Data Analysis

Notebook: `notebooks/03_eda.ipynb`

Main tasks completed:

- Plotted histograms and KDE curves for major numerical variables.
- Compared sale price across categories using grouped boxplots.
- Built a correlation heatmap for the most relevant numeric features.
- Created a scatter plot with a third visual variable.
- Computed grouped summaries of average sale price by neighborhood.

### 4. Math Basics

Notebook: `notebooks/04_math.ipynb`

Main tasks completed:

- Computed the mean and standard deviation of `saleprice`.
- Standardized one column manually and compared it with `StandardScaler`.
- Calculated cosine similarity between extreme records.
- Estimated a simple probability related to price and quality.

## Key Results

- Mean sale price: `180,786.26`
- Median sale price: `160,000`
- Standard deviation of sale price: about `79,899`
- Strongest positive numeric relationships with sale price include:
  - `gr_liv_area` (`0.710`)
  - `garage_cars` (`0.654`)
  - `garage_area` (`0.645`)
  - `total_bsmt_sf` (`0.644`)
  - `1st_flr_sf` (`0.636`)

Neighborhoods with the highest average sale prices:

- `Noridge`
- `Nridght`
- `Timber`
- `Somerst`
- `Crawfor`

Neighborhoods with the lowest average sale prices:

- `Idotrr`
- `Oldtown`
- `Brkside`
- `Edwards`
- `Sawyer`

## How to Run

1. Install the required libraries.
2. Open the notebooks in Jupyter.
3. Run all cells from top to bottom.

Recommended order:

1. `notebooks/01_cleaning.ipynb`
2. `notebooks/02_features.ipynb`
3. `notebooks/03_eda.ipynb`
4. `notebooks/04_math.ipynb`

## Deliverables

This repository includes all required deliverables:

- Jupyter notebooks for each phase of the capstone
- Cleaned and engineered datasets
- `requirements.txt`
- A written report in English

## Final Submission Checklist

This project is arranged to match the capstone submission requirements:

- `notebooks/01_cleaning.ipynb`
- `notebooks/02_features.ipynb`
- `notebooks/03_eda.ipynb`
- `notebooks/04_math.ipynb`
- `report/report.md`
- `data/raw/AmesHousing.csv`
- `data/cleaned/AmesHousing_cleaned.csv`
- `data/cleaned/AmesHousing_features.csv`
- `requirements.txt`
- `README.md`

Before submission, make sure:

- All notebooks run from top to bottom without errors.
- The cleaned CSV files remain inside `data/cleaned/`.
- Charts include titles and labeled axes.
- The report includes at least one chart when exported or submitted.
- Relative paths are used throughout the notebooks.

## Report

The full written report is available at `report/report.md`.

## Notes

- The cosine similarity calculation in the math notebook now handles numeric conversion and missing values safely before comparing the highest-priced and lowest-priced houses.
- The project emphasizes clarity, reproducibility, and explanation of each analytical step.
