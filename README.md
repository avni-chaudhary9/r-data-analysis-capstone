# R Data Analysis Capstone: Exploratory Analysis Pipeline

## Project Objective
This project implements the exploratory data analysis (EDA) pipeline structure modeled after the [NIGMS Biomedical Biomarker Discovery Framework](https://github.com/NIGMS/Analysis-of-Biomedical-Data-for-Biomarker-Discovery). Applying this structured approach to the Palmer Penguins environmental dataset allows for the evaluation of physical phenotypic variations across distinct wildlife species and island habitats.

## Business & Analytical Goals
* Clean and handle missing feature metrics (`NA` values) across observation cohorts.
* Conduct structural profiling of continuous numeric biological dimensions.
* Execute comparative data visualization across discrete species partitions.

## Technologies & Core Packages Used
* **Language Environment**: R (`IRkernel` integration for Jupyter Notebooks)
* **Data Wrangling**: `tidyverse`, `dplyr`
* **Statistical Visualization**: `ggplot2`

## Key Findings & Operational Insights
1. **Clear Morphological Separation**: Gentoo penguins display significantly higher overall body mass metrics (ranging between 4,800g and 6,000g) relative to Chinstrap and Adelie populations.
2. **Flipper to Bill Ratios**: A strong positive correlation exists between flipper length and bill length across all observed populations.
3. **Data Completeness**: Dropping minimal null value cells ($<3\%$) preserved the integrity of downstream statistical evaluations without skewing variance.

