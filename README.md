# Used Cars Analysis

## Overview

This project investigates the factors associated with used car prices using two independent datasets. It applies data cleaning, exploratory data analysis, data visualization, correlation analysis, regression, and statistical hypothesis testing to identify relationships between vehicle characteristics and selling prices.

## Project Structure

```text
used-cars-analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 02_data_exploration.ipynb
├── src/
├── visualizations/
├── requirements.txt
└── README.md
```

## Data Sources

The analysis uses two independent datasets:

1. **CarDekho Used Car Dataset**
   - Source: [Kaggle – CarDekho Used Car Data](https://www.kaggle.com/datasets/manishkr1754/cardekho-used-car-data)
   - Contains used car listings and vehicle specifications, including age, kilometres driven, fuel type, transmission, engine capacity, power, and selling price.

2. **Cars Datasets 2025**
   - Source: [Kaggle – Cars Datasets 2025](https://www.kaggle.com/datasets/abdulmalik1518/cars-datasets-2025)
   - Contains vehicle specifications and reference prices from a separate source.

## Methodology

The project follows these main stages:

- Data inspection, cleaning, and validation.
- Handling missing values, duplicates, and outliers.
- Data transformation and preparation.
- Exploratory Data Analysis (EDA).
- Descriptive statistics and data aggregation.
- Data visualization using histograms, scatterplots, boxplots, and correlation heatmaps.
- Comparison of vehicle characteristics and prices across datasets.
- Pearson and Spearman correlation analysis.
- Simple and multiple linear regression.
- Statistical hypothesis testing using Welch's independent two-sample t-test and One-Way ANOVA.
- Calculation of 95% confidence intervals.
- Interpretation of results and discussion of limitations.

## Key Findings

- Maximum power showed the strongest positive correlation with selling price among the examined numerical features.
- Vehicle age and kilometres driven showed negative relationships with selling price.
- The multiple linear regression model achieved an R-squared value of 0.651 on the test dataset.
- Welch's t-test identified a statistically significant difference in mean selling prices between manual and automatic transmission vehicles.
- One-Way ANOVA identified statistically significant differences in mean selling prices across Petrol, Diesel, CNG, and LPG vehicles.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/AngelIgnatov55/used-cars-analysis.git
2.Navigate to the project directory: cd used-cars-analysis
3.Install the required dependencies: pip install -r requirements.txt
4.Launch Jupyter Notebook: jupyter notebook
5.Open notebooks/02_data_exploration.ipynb and run the cells.
Note: Download the datasets from the sources listed above and place them in the appropriate data/raw/ directory before running the notebook.


## Limitations

The datasets may represent different markets, vehicle years, conditions, and specifications. Comparisons should therefore be interpreted cautiously.

Statistical associations do not establish causation. The regression model also does not account for every factor that may influence used car prices.

## Repository Contents

The Jupyter Notebook contains the main analysis, code, visualizations, statistical tests, and interpretations. The `visualizations/` directory contains exported figures generated during the analysis.