# EDA -- EXPLORATORY DATA ANALYSIS📊

## Overview  
A quick Exploratory Data Analysis (EDA) covering data loading, inspection, cleaning, handling missing values, removing duplicates, type conversions, and basic univariate/bivariate exploration, correlations, and outlier checks.

## 1️⃣ Loading Dataset
- Imported pandas, numpy, seaborn, matplotlib.
- Loaded the dataset.
- Viewed initial rows using df.head().

## 2️⃣ Data Inspection
- Checked data types & nulls with df.info().
- Verified shape using df.shape.
- Viewed summary statistics using df.describe().

## 3️⃣ Missing Values
- Calculated missing counts & percentages.
- Identified columns needing imputations.

## 4️⃣ Handling Missing Values
- Filled numerical features (mean/median).
- Filled categorical features (mode).
- Dropped columns with very high missing values.
- Rechecked missing values.

## 5️⃣ Handling Duplicates
- Checked duplicates using df.duplicated().sum().
- Removed duplicates with df.drop_duplicates().

## 6️⃣ Data Type Conversion
- Converted suitable columns to categorical types.

## 7️⃣ Univariate Analysis
- Numerical: histograms, boxplots.
- Categorical: count plots.

## 8️⃣ Bivariate Analysis
- Numerical vs Categorical: boxplots.
- Categorical vs Categorical: grouped comparisons.

## 9️⃣ Correlation Analysis
- Computed correlation matrix.
- Visualized using a heatmap.

## 🔟 Outlier Detection
- Used IQR to detect outliers.
- Capped extreme values.
- Verified changes using boxplots.
