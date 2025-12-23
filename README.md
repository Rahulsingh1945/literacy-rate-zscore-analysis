# Literacy Rate Z-Score Analysis

## Overview
This repository contains a statistical analysis of district-level literacy rates using Python. The objective of this analysis is to understand the distribution of literacy rates, assess whether a normal distribution is a reasonable model, and compute z-scores to identify potential outliers.

This work focuses on **exploratory data analysis and statistical validation**, not predictive modeling.

## Dataset
- District-wise literacy rate data
- Key column analyzed: `OVERALL_LI` (overall literacy rate per district)

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- SciPy (`scipy.stats`)

## Analysis Steps
1. **Exploratory Data Analysis**
   - Plotted a histogram of district literacy rates
   - Assessed the shape, symmetry, and central tendency of the data

2. **Distribution Assessment**
   - Observed an approximately bell-shaped and symmetric distribution
   - Determined that a normal distribution is a reasonable approximation

3. **Descriptive Statistics**
   - Computed the mean literacy rate (~73%)
   - Computed standard deviation to understand data spread

4. **Z-Score Calculation**
   - Standardized literacy rates using `scipy.stats.zscore`
   - Added a `Z_SCORE` column to measure deviation from the mean
   - Used z-scores as a basis for identifying potential outliers (±3 SD rule)

## Key Insights
- District literacy rates are approximately normally distributed
- Most districts fall within expected ranges around the mean
- Z-scores help distinguish normal variation from extreme values

## Scope & Limitations
- This is a **guided statistical analysis exercise**
- No predictive modeling or causal inference is performed
- Outlier thresholds are based on standard statistical conventions

