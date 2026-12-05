# Retail Transaction Data Analysis
### NextHikes IT Solutions | Exploratory Data Analysis Project

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on large-scale retail transaction data to identify meaningful patterns in customer purchasing behaviour, product performance, pricing, discounts, returns and delivery operations.

The objective is to transform raw retail transaction data into meaningful business insights through statistical analysis, data visualization and evidence-based recommendations.

The analysis examines relationships between numerical and categorical variables, identifies potential outliers, evaluates data quality and investigates business performance across different customer and product segments.

## 2. Business Problem

Retail organizations generate large volumes of transaction data across customers, products, payment methods and delivery channels.

Without systematic analysis, it becomes difficult to understand:

- Which customer segments contribute most to revenue?
- Which product categories perform best?
- How do discounts relate to transaction value and quantity?
- Which categories have higher return rates?
- How does delivery performance vary across shipping methods?
- Which numerical variables have meaningful statistical relationships?
- What opportunities exist to improve operational and commercial performance?

This project addresses these questions through structured exploratory and statistical analysis.

## 3. Project Objectives

- Understand the structure and quality of retail transaction data.
- Perform univariate, bivariate and multivariate analysis.
- Analyze numerical and categorical variables.
- Identify potential outliers using statistical methods.
- Measure correlations between numerical variables.
- Investigate categorical relationships using statistical tests.
- Evaluate customer segment and product category performance.
- Analyze discounts, returns and delivery performance.
- Generate business insights and actionable recommendations.
- Present results through a professional PDF report, HTML report and interactive dashboard.

## 4. Dataset Description

The dataset contains 100,000 expected records and 18 expected variables.

| Variable | Description |
|---|---|
| customer_id | Customer identifier |
| age | Customer age |
| gender | Customer gender |
| city | Customer city |
| state | Customer state |
| customer_segment | Customer classification |
| order_id | Transaction identifier |
| order_date | Transaction date |
| product_category | Product category |
| product_subcategory | Product subcategory |
| product_price | Product unit price |
| quantity | Quantity purchased |
| discount_percentage | Applied discount percentage |
| final_price | Recorded final transaction value |
| payment_method | Payment method |
| shipping_type | Shipping method |
| delivery_days | Delivery duration |
| return_status | Transaction return status |

The actual dataset dimensions and quality metrics are validated during notebook execution.

## 5. Technology Stack

### Programming and Analysis
- Python
- Pandas
- NumPy
- SciPy

### Data Visualization
- Matplotlib
- Seaborn
- Plotly

### Statistical Analysis
- Pearson correlation
- Spearman correlation
- Welch's independent t-test
- Mann-Whitney U test
- One-way ANOVA
- Kruskal-Wallis test
- Chi-square test
- Cramér's V
- Confidence intervals
- Cohen's d

### Reporting
- ReportLab
- HTML
- Jupyter Notebook
- VS Code

## 6. Analytical Methodology

### 6.1 Data Understanding and Quality Assessment

- Dataset structure and dimensions
- Column and data type inspection
- Missing value investigation
- Duplicate record investigation
- Numerical and categorical profiling
- Date validation
- Business rule validation

### 6.2 Outlier Analysis

Potential outliers are investigated using:

- Interquartile Range (IQR)
- Z-score
- Modified Z-score
- Percentile-based analysis

Statistical outliers are not automatically treated as data errors.

### 6.3 Univariate Analysis

Numerical variables:
- Mean
- Median
- Standard deviation
- Variance
- Minimum and maximum
- Quartiles
- Skewness
- Kurtosis
- Histograms
- Boxplots

Categorical variables:
- Frequency distribution
- Category percentages
- Count plots

### 6.4 Bivariate Analysis

Numerical versus numerical:
- Scatterplots
- Pearson correlation
- Spearman correlation

Categorical versus numerical:
- Grouped descriptive statistics
- Boxplots

Categorical versus categorical:
- Cross-tabulation
- Chi-square test
- Cramér's V

### 6.5 Multivariate Analysis

- Correlation heatmap
- Pairplot
- Customer segment and product category analysis
- Discount and category comparisons
- Delivery and return analysis

### 6.6 Statistical Analysis

Hypothesis testing is used to investigate selected relationships and group differences.

The analysis considers statistical significance alongside effect sizes, sample sizes and business relevance.

## 7. Business Analysis Areas

### Customer Analytics
Evaluate customer segments using transaction counts, unique customers, revenue contribution and average transaction value.

### Product Analytics
Evaluate product categories using revenue, quantity sold and average transaction value.

### Pricing and Discount Analytics
Investigate discount distribution and its association with transaction values and quantities.

### Returns Analytics
Compare return rates across product categories and customer segments.

### Delivery Analytics
Compare delivery duration and variability across shipping methods.

### Payment Analytics
Examine transaction distribution and revenue across payment methods.

## 8. Project Deliverables

The project produces:

- Exploratory Data Analysis Jupyter Notebook
- Data quality and statistical summary tables
- Univariate analysis charts
- Bivariate analysis charts
- Multivariate analysis charts
- Outlier analysis
- Statistical testing results
- PDF business report
- HTML business report
- Interactive retail business dashboard

## 9. Business Value

The analysis provides an evidence-based foundation for:

- Customer retention and segmentation strategies
- Product assortment and inventory planning
- Pricing and discount evaluation
- Return-rate investigation
- Delivery performance improvement
- Payment experience optimization
- Further predictive analytics development

Revenue should not be interpreted as profit because cost and margin information is not included in the described dataset.

## 10. Analytical Limitations

- Correlation does not establish causation.
- Statistical significance does not necessarily imply business importance.
- Historical transaction patterns do not independently forecast future demand.
- Return-rate interpretation depends on consistent return-status values.
- Profitability analysis requires product cost and margin data.
- Predictive modelling requires additional model development and validation.

## 11. Conclusion

This project demonstrates a structured approach to analyzing large-scale retail transaction data using Python, statistical methods and visualization techniques.

By combining descriptive analysis, relationship exploration, hypothesis testing and business interpretation, the project translates transaction-level data into insights that can support customer strategy, product planning and operational improvement.

The resulting analytical reports and dashboard provide complementary views of retail business performance.