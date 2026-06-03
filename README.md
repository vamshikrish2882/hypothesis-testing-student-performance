# Project Summary

## Objective

The objective of this project was to determine whether a statistically significant difference exists in math scores between male and female students using a public dataset.

## Dataset

The Student Performance Dataset was used for this analysis. The dataset contains demographic information and academic performance scores for students.

## Methodology

The analysis followed these steps:

1. Loaded and explored the dataset using Pandas.
2. Formulated null and alternative hypotheses.
3. Performed Exploratory Data Analysis (EDA) using histograms and boxplots.
4. Evaluated statistical assumptions using:
   - Shapiro-Wilk Test for Normality
   - Levene's Test for Homogeneity of Variance
5. Conducted an Independent Two-Sample T-Test to compare average math scores between male and female students.
6. Interpreted the test results and drew conclusions based on statistical evidence.

## Results

- T-Statistic: 5.3832
- P-Value: 9.12 × 10⁻⁸

Since the p-value is significantly lower than the significance level (α = 0.05), the null hypothesis was rejected.

## Conclusion

The analysis found strong statistical evidence that average math scores differ significantly between male and female students in the dataset.

This project demonstrates the practical application of hypothesis testing, exploratory data analysis, and statistical decision-making using public data.