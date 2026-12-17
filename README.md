# auto_mpg_analysis

### Exploratory Data Analysis & Multiple Linear Regression

An exploratory data analysis and regression project investigating the relationship between vehicle characteristics and fuel efficiency.

## Project Overview

The objective is to explore how vehicle weight, horsepower, and model year are associated with fuel efficiency, measured in miles per gallon (MPG).

The project includes data inspection, cleaning, visualization, and comparison of two multiple linear regression models.

## Dataset

- **Source:** [Auto MPG Dataset – Seaborn Data](https://github.com/mwaskom/seaborn-data/blob/master/mpg.csv)
- **Initial observations:** 398
- **Variables:** 9
- **Observations after cleaning:** 392
- **Target variable:** `mpg`

Six observations containing missing values were removed. No duplicate rows were found.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

## Methodology

1. **Data Inspection** — examining dataset structure, variables, and descriptive statistics.
2. **Data Cleaning** — identifying missing values and checking duplicates.
3. **Exploratory Data Analysis** — visualizing MPG distribution, weight versus MPG, and correlations.
4. **Regression Modeling** — estimating two Ordinary Least Squares (OLS) models.

### Models

- **Model 1:** `mpg ~ weight + horsepower`
- **Model 2:** `mpg ~ weight + horsepower + model_year`

## Results

Both models were estimated using the same cleaned dataset (392 observations).

| Metric | Model 1 | Model 2 |
|---|---:|---:|
| R-squared | 0.706 | 0.808 |
| Adjusted R-squared | 0.705 | 0.807 |
| Residual Standard Error | 4.24 | 3.43 |

Model 2 provides a better in-sample fit, with a higher Adjusted R-squared and a lower Residual Standard Error.

## Key Findings

- Vehicle weight has a strong negative association with fuel efficiency.
- Newer model years are associated with higher MPG.
- Weight and horsepower are strongly correlated, suggesting possible multicollinearity.
- Horsepower is not statistically significant in Model 2.

## Limitations

This analysis is observational and does not establish causation. No separate test set or cross-validation was used, so the predictive performance on unseen data remains unknown.

## Project Structure

```text
auto-mpg-analysis/
├── auto_mpg_analysis.ipynb
├── auto_mpg_analysis.pdf
└── README.md
```

## Disclaimer

This project was developed for educational purposes and does not constitute financial or professional advice.
