# Customer Behavior Analysis Using Statistics

## Project Overview

This project focuses on analyzing customer purchasing behavior, spending patterns, customer churn and email campaign performance using descriptive and inferential statistical techniques in Python.

The objective is to extract meaningful insights from customer data to support customer retention, marketing strategies and data-driven business decisions.

## Dataset Description

The dataset contains 5,000 customer records with seven attributes.

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Gender of the customer |
| Region | Geographical region |
| PurchaseAmount | Amount spent by the customer |
| ProductCategory | Category of product purchased |
| Churn | Customer churn status (Yes/No) |
| CampaignGroup | Email campaign group (A/B) |

## Tools and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Data Preprocessing

- Checked for duplicate records.
- Identified missing values.
- Excluded missing values from relevant statistical calculations.
- Excluded zero purchase amounts when calculating measures of central tendency.
- Retained zero purchase amounts for the remaining purchase amount analyses.
- Identified outliers using the Interquartile Range (IQR) method.

## Statistical Analysis

| No. | Analysis | Statistical Method |
|---|---|---|
| 1 | Measures of central tendency | Mean, Median and Mode |
| 2 | Outlier detection | Interquartile Range (IQR) |
| 3 | Distribution symmetry | Skewness and Kurtosis |
| 4 | Spending comparison by gender | Two-Sample Z-Test |
| 5 | Product category and customer churn | Chi-Square Test |
| 6 | Regional spending comparison | One-Way ANOVA |
| 7 | Email campaign performance | A/B Testing using Z-Test |
| 8 | Normality assessment | Shapiro-Wilk Test |
| 9 | Sampling distribution | Central Limit Theorem |
| 10 | Estimation of average spending | 95% Confidence Interval |

## Key Findings

### 1. Measures of Central Tendency

For positive purchase amounts:

- Mean: 1,025.52
- Median: 1,009.58
- Reported mode: 1,018.78

### 2. Outlier Detection

The IQR method identified 15 high-value outliers ranging from 2,316.19 to 2,688.88.

### 3. Skewness and Kurtosis

- Skewness: 0.1061
- Kurtosis: -0.2615

The distribution is approximately symmetrical with a slight positive skew and negative excess kurtosis.

### 4. Gender-Based Spending Analysis

- Male average spending: 1,019.18
- Female average spending: 987.87
- P-value: 0.0254

A statistically significant difference was observed at the 5% significance level.

### 5. Product Category and Customer Churn

The Chi-Square test returned a p-value of 0.8204, indicating no statistically significant association between product category and customer churn.

### 6. Regional Spending Analysis

The One-Way ANOVA test returned a p-value of 0.7605, indicating no statistically significant difference in average spending across regions.

### 7. Email Campaign Performance

- Campaign A: 1,011.95
- Campaign B: 994.34
- P-value: 0.2138

Campaign A recorded higher average spending, but the difference was not statistically significant.

### 8. Normality Assessment

The Shapiro-Wilk test indicated that PurchaseAmount does not strictly follow a normal distribution.

### 9. Central Limit Theorem

Using 1,000 random samples of size 30:

- Original mean: 1,003.95
- Mean of sample means: 1,002.79
- Standard deviation of sample means: 87.34
- Estimated standard error: 88.02

The sampling distribution was approximately normal, demonstrating the Central Limit Theorem.

### 10. Confidence Interval

The 95% confidence interval for average PurchaseAmount is:

**990.38 – 1,017.52**

The estimated population mean is 1,003.95.

## Data Visualization

The project includes the following visualizations:

- Box plots for outlier detection.
- Histograms with KDE curves for distribution analysis.
- Bar charts for gender, regional and campaign comparisons.
- Grouped bar charts for customer churn analysis.
- Sampling distribution histograms.
- Error bar plots for confidence intervals.

## Business Insights

- Gender-based spending differences may warrant further investigation for customer segmentation.
- High-spending customers may provide opportunities for customer loyalty initiatives.
- Product category alone does not show a statistically significant association with customer churn.
- Regional spending differences are not statistically significant.
- Further campaign testing is recommended before selecting Campaign A over Campaign B.

## How to Run the Project

1. Download or clone the repository.
2. Install the required Python libraries:

   `pip install numpy pandas matplotlib seaborn scipy statsmodels`

3. Place `customer_behavior.csv` in the project directory.
4. Update the dataset path in the notebook.
5. Open `Statistics_project.ipynb` using Jupyter Notebook or Google Colab.
6. Run all cells sequentially.

## Conclusion

This project demonstrates the practical application of descriptive statistics, probability distributions, hypothesis testing and inferential statistics to customer behavior analysis.

The findings provide valuable insights into customer spending, churn and marketing campaign performance while demonstrating the importance of statistical significance in business decision-making.

## Author

**Neethu Joseph**

## Project Type

Academic Project | Statistical Analysis | Data Science
