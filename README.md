# London COVID-19 Vaccination Data Analysis

## Project Overview

Mathematics and statistics have always been among my favourite areas of study, particularly working with numerical data and investigating relationships between variables. I completed this individual project during my Chemistry with Mathematics degree at UCL to apply these interests to a real-world public health question.

The aim was to investigate the demographic and socioeconomic factors associated with COVID-19 vaccination rates in London.

The project involved analysing 982 observations using Stata, conducting exploratory data analysis, comparing statistical models and investigating relationships between different variables.

I was particularly interested in understanding how statistical methods could be used to identify patterns in vaccination uptake and assess which variables were useful in explaining differences in vaccination rates.

## Tools and Statistical Methods

- Stata:Statistical analysis, regression modelling and data visualisation.
- Exploratory data analysis:Investigating data distributions, relationships and potential outliers.
- Descriptive statistics:Summarising and interpreting numerical data.
- Correlation analysis:Assessing the strength and direction of relationships between variables.
- Simple linear regression:Investigating relationships between individual explanatory variables and vaccination rates.
- Multiple linear regression:Examining relationships between several explanatory variables and vaccination rates.
- Model evaluation:Comparing adjusted R-squared, p-values and root mean squared error (RMSE).
- Hypothesis testing and one-way ANOVA:Investigating differences in average vaccination rates across groups.
- Regression diagnostics:Assessing statistical assumptions using Q-Q plots and residual plots.

## How I Carried Out the Analysis

- Conducted exploratory data analysis using descriptive statistics, histograms and scatter plots to understand data distributions.
- Investigated relationships between variables and identified potential outliers.
- Performed correlation analysis to identify variables associated with vaccination rates.
- Developed simple linear regression models and compared variable transformations to investigate model fit.
- Evaluated and compared seven regression models using adjusted R-squared, p-values and root mean squared error (RMSE).
- Conducted regression diagnostics using Q-Q plots and residual plots to assess statistical assumptions.
- Used one-way ANOVA to investigate differences in average vaccination rates across groups.
- Interpreted the statistical results and considered the limitations of the analysis before drawing conclusions.

I particularly enjoyed comparing the regression models because it allowed me to apply the mathematical and statistical methods I had studied at university to a practical problem. Rather than relying on a single measure of model performance, I had to consider several statistical measures when evaluating the different models.

## Key Findings

- Vaccination rates showed a negative relationship with the proportion of households receiving benefits.
- Areas with a higher proportion of people aged over 65 tended to have higher vaccination rates.
- My selected multiple regression model achieved an adjusted R-squared of 0.7513.
- Adding further explanatory variables did not necessarily improve the model.
- Average vaccination rates differed across the political groups examined.

I found it interesting that different demographic and socioeconomic variables showed different relationships with vaccination rates. The analysis gave me the opportunity to investigate both the strength and direction of these relationships while recognising that statistical associations do not necessarily establish causation.

## Most Interesting Finding

One of the most interesting parts of the project was comparing seven regression models and discovering that adding more explanatory variables did not always improve model performance.

I enjoyed investigating how the inclusion of different variables affected the statistical results and comparing the models using adjusted R-squared, p-values and RMSE.

My selected multiple regression model achieved an adjusted R-squared of 0.7513. However, selecting a suitable model involved considering more than a single numerical measure, including the statistical significance of variables and the underlying regression assumptions.

This reinforced my understanding that a more complex statistical model is not necessarily a better one. What I found particularly rewarding was using statistical evidence to evaluate the models rather than assuming that including more information would automatically produce better results.

## Data Visualisations

I used statistical visualisations throughout the analysis to investigate relationships between variables, assess regression assumptions and compare vaccination rates across groups.

I enjoyed this aspect of the project because visualising the data helped me understand patterns and potential issues that were not always immediately apparent from numerical outputs alone.

### Vaccination Rates vs Household Benefits

![Vaccination rates and household benefits](Vaccination_vs_Household_Benefits.png)

The scatter plot shows a negative relationship between the proportion of households receiving benefits and vaccination rates.

### Vaccination Rates vs Population Aged Over 65

![Vaccination rates and older population](Vaccination_vs_Over65.png)

The scatter plot shows a positive relationship between vaccination rates and the proportion of people aged over 65.

### Multiple Regression Q-Q Plot

![Regression Q-Q plot](Regression_QQ_Plot.png)

I used this diagnostic plot to assess whether the regression residuals followed an approximately normal distribution.

### Multiple Regression Residual Plot

![Regression residual plot](Regression_Residual_Plot.png)

I used this plot to assess whether the variance of the residuals remained consistent across the fitted values, investigating the assumption of homoscedasticity.

### Vaccination Rates by Political Group

![Vaccination rates by political group](Vaccination_Rates_Group_Comparison.png)

I compared average vaccination rates across three groups to investigate differences in vaccination uptake.

## Limitations

- Statistical associations do not necessarily establish cause and effect.
- Other explanatory variables not included in the dataset may help explain differences in vaccination rates.
- The group comparison indicated unequal variances, which limits the interpretation of the standard ANOVA results.
- The original dataset and Stata code are no longer available to me, so the analysis cannot currently be reproduced.
- This repository presents selected statistical outputs and findings from my original university project.

An important part of the project was recognising that obtaining a statistical result does not automatically mean that the conclusion is reliable. Checking model assumptions, understanding methodological limitations and interpreting results carefully are essential parts of producing trustworthy analytical findings.

## What I Learned

This project helped me develop my understanding of statistical analysis, regression modelling, hypothesis testing and model evaluation through their application to a real-world dataset.

What I enjoyed most was working through the statistical results, comparing different models and investigating why certain approaches performed better than others. It allowed me to apply the mathematical and statistical methods that I had particularly enjoyed studying during my degree.

I also found it rewarding to investigate relationships within the data and assess whether the statistical evidence supported the conclusions being drawn.

The project reinforced my enjoyment of quantitative problem-solving and taught me the importance of statistical assumptions, analytical accuracy and recognising the limitations of a dataset.

It demonstrated how mathematics and statistics can be applied to real-world questions and encouraged me to continue developing my statistical knowledge and technical skills within data analysis.
