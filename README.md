# London COVID-19 Vaccination Data Analysis

## Project Overview

I completed this individual project during my Chemistry with Mathematics degree at UCL to investigate the demographic and socioeconomic factors associated with COVID-19 vaccination rates in London.

The project involved analysing 982 observations using Stata, comparing statistical models and investigating relationships between different variables.

## Tools and Statistical Methods

- Stata
- Exploratory data analysis
- Descriptive statistics
- Correlation analysis
- Simple linear regression
- Multiple linear regression
- One-way ANOVA
- Statistical visualisation

## How I Carried Out the Analysis

- Used summary statistics, histograms and scatter plots to understand the distribution of the data.
- Investigated relationships between variables and identified potential outliers.
- Compared correlations to identify variables associated with vaccination rates.
- Developed simple linear regression models and compared different variable transformations.
- Compared seven regression models using adjusted R-squared, p-values and root mean squared error.
- Used Q-Q plots and residual plots to investigate regression assumptions.
- Compared average vaccination rates across different groups.

## Key Findings

- Vaccination rates showed a negative relationship with the proportion of households receiving benefits.
- Areas with a higher proportion of people aged over 65 tended to have higher vaccination rates.
- My selected multiple regression model achieved an adjusted R-squared of 0.7513.
- Adding further variables did not necessarily improve the model.
- Average vaccination rates differed across the political groups examined.

## Data Visualisations

### Vaccination Rates vs Household Benefits

![Vaccination rates and household benefits](Vaccination_vs_Household_Benefits.png)

The graph shows a negative relationship between household benefit levels and vaccination rates.

### Vaccination Rates vs Population Aged Over 65

![Vaccination rates and older population](Vaccination_vs_Over65.png)

The graph shows a positive relationship between vaccination rates and the proportion of people aged over 65.

### Multiple Regression Q-Q Plot

![Regression Q-Q plot](Regression_QQ_Plot.png)

I used this plot to investigate whether the regression residuals followed a normal distribution.

### Multiple Regression Residual Plot

![Regression residual plot](Regression_Residual_Plot.png)

I used this plot to investigate whether the spread of residuals remained consistent across the fitted values.

### Vaccination Rates by Political Group

![Vaccination rates by political group](Vaccination_Rates_Group_Comparison.png)

I compared average vaccination rates across three groups to investigate differences in vaccination uptake.

## Limitations

- Statistical relationships do not necessarily establish cause and effect.
- Other factors not included in the dataset may help explain differences in vaccination rates.
- The group comparison indicated unequal variances, which limits the interpretation of the standard ANOVA results.
- The original dataset and Stata code are no longer available to me, so the analysis cannot currently be reproduced.
- This repository presents selected outputs and findings from my original university project.

## What I Learned

This project helped me understand how statistical methods can be used to investigate real-world questions.

One of the most interesting parts was comparing different regression models and finding that adding more variables did not always improve the model.

It also taught me the importance of checking statistical assumptions, investigating unexpected results and recognising the limitations of an analysis before drawing conclusions.
