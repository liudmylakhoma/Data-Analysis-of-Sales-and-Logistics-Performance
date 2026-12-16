# Global Product Sales: Exploratory Data Analysis

Project link: **https://colab.research.google.com/drive/1M0jQCwmuFIbjn-YSW7_-5QJAmSNMKmzy?usp=sharing**
- **Notebook Language:** Ukrainian

## About the Project

This project focuses on exploring sales data from an international company that operates through both online and offline sales channels. The dataset covers the period from January 2010 to July 2017.

The main purpose of the project was to prepare the data for analysis, explore business performance, find sales and profit patterns, and identify areas that could be improved.

Three datasets were cleaned and combined using Python. The analysis includes product performance, geographic sales distribution, channel comparison, shipping times, and changes in business results over time.

The project was completed in Python using Pandas, NumPy, Matplotlib, Seaborn, and SciPy.


## Questions Explored

During the analysis, I focused on the following questions:

- Which product categories bring the most revenue and profit?
- Which products have the highest and lowest profit margins?
- What countries and regions perform best?
- Are there major differences between Online and Offline sales?
- How many days pass between placing an order and shipping it?
- Does shipping time have any connection with profit?
- What changes can be seen in sales and profit over the years?
- Are there any differences between weekdays or seasonal sales patterns?
- What data issues should be considered when making business decisions?

## Data Overview

The analysis is based on three CSV files:

| Dataset | Description |
|---|---|
| `events.csv` | 1,330 orders with dates, priority, sales channel, units sold, unit price, and unit cost |
| `products.csv` | Information about 12 product categories |
| `countries.csv` | Data on 249 countries, including regions and sub-regions |

The datasets were connected using two keys:

- `Product ID` → `products.id`
- `Country Code` → `countries.alpha-3`

The original dataset does not contain currency information, so all financial results are presented in conventional monetary units.

## Data Preparation and Cleaning

Before starting the analysis, I checked the datasets and fixed several data-quality problems.

Main steps:

- Checked all columns for missing values.
- Kept 82 orders (6.17%) without a country code and labeled them as `Unknown`. These orders account for approximately 103M in revenue.
- Replaced 2 missing values in `Units Sold` with the median for the corresponding product category.
- Fixed the `NA` country code issue: Pandas had interpreted it as a missing value instead of Namibia's country code.
- Assigned `Other` as the region for Antarctica because no region was available.
- Converted `Order Date` and `Ship Date` into datetime format.
- Standardized `Order Priority` and `Sales Channel` values by removing extra spaces and fixing inconsistent capitalization.
- Created additional columns for revenue, cost, profit, profit margin, shipping days, year, month, and weekday.

After all cleaning steps, the final dataset contained **1,330 orders with no missing values**.

## Main Business Metrics

The overall results provide a general picture of the company's performance.

| Metric | Result |
|---|---:|
| Total orders | 1,330 |
| Total revenue | 1,704.6M |
| Total cost | 1,202.7M |
| Total profit | 501.8M |
| Overall profit margin | 29.4% |
| Units sold | 6.59M |
| Countries covered | 45 |
| Average shipping time | 24.8 days |

## Key Findings

### 1. Product Category Performance

Different product categories show very different results in terms of revenue, profit, and profitability.

- **Office Supplies** generated the highest revenue at approximately 402M, representing 24% of total revenue. It also had the highest sales volume, with about 618K units sold.
- **Cosmetics** was the most profitable category, generating 92.7M in profit.
- Office Supplies and Household followed with 78.0M and 73.0M in profit.
- **Clothes** had the highest profit margin at 67.2%.
- Meat showed the lowest margin at 13.6%.
- Office Supplies and Meat generated significant revenue but had relatively low margins.
- Beverages and Fruits sold around 600K units each but contributed comparatively little profit.

These results suggest that high sales volume does not always mean high profitability.

### 2. Geographic Sales Performance

Europe was the company's strongest market.

- Europe accounted for approximately 88% of total revenue and 88% of all orders.
- Total profit from Europe reached about 449M.
- Southern Europe was the most profitable sub-region, generating 166.7M.
- The top three countries by profit were:
  1. Andorra — 15.4M
  2. Ukraine — 14.8M
  3. Malta — 14.6M

Another important finding was the impact of incomplete geographic information. Orders with an unknown country generated approximately 103M in revenue.

This makes accurate country data important for understanding the company's market performance.

### 3. Online vs Offline Sales

The two sales channels showed very similar results.

| Metric | Offline | Online |
|---|---:|---:|
| Revenue | 874M | 830M |
| Share of revenue | 51% | 49% |
| Profit | 254M | 248M |
| Profit margin | 29.0% | 29.9% |

Offline sales generated slightly more revenue and profit. However, the Online channel had a higher profit margin.

Overall, neither channel clearly dominates, and both contribute significantly to business results.

### 4. Shipping Time Analysis

On average, it took **24.8 days** from placing an order to shipping it.

Shipping time varied across product categories:

- Personal Care had the shortest average time — 20.7 days.
- Cereal had the longest average time — 27.2 days.

There were also differences between geographic sub-regions. ANOVA showed that these differences were statistically significant (p = 0.0096).

- Eastern Europe had the longest shipping time — 27.0 days.
- Northern Europe had the shortest — 23.0 days.

At the country level:

- Hungary had the longest average shipping time — 32.6 days.
- Croatia had the shortest — 18.2 days.

I also checked whether order priority affected shipping speed. The results showed no statistically significant difference (p = 0.25).

This means that high-priority orders were not shipped noticeably faster.

### 5. Relationship Between Shipping Time and Profit

I used Pearson correlation to check whether shipping time was connected with order profitability.

The correlation coefficient was **0.06**, which indicates almost no linear relationship between these variables.

Based on this result, shipping time does not appear to be an important factor in explaining profit differences.

### 6. Sales and Profit Over Time

The company did not show consistent growth throughout the entire period.

Some important changes were identified:

- The highest annual profit was recorded in 2012 — 87.9M.
- Profit decreased in 2013, mainly because of lower results in Cosmetics.
- Another noticeable decline happened in 2016, mostly due to Office Supplies.
- Data for 2017 is incomplete and covers only the period up to July 23.

When comparing the same period in 2017 with 2016:

- Revenue increased by 19.6%.
- Profit increased by 13.6%.

This indicates positive performance in the available part of 2017, although the full year cannot be compared directly.

### 7. Weekday and Seasonal Patterns

I also explored whether sales results changed depending on the day of the week or the month.

**Weekday analysis:**

- Friday had the highest total profit — 79.2M.
- Thursday had the lowest — 64.3M.
- However, the number of orders across weekdays did not differ significantly (chi-square p = 0.31).

Therefore, the observed differences in weekday profit may simply be random variation.

**Seasonality analysis:**

No clear seasonal pattern was found across the business as a whole.

Some individual categories showed possible monthly peaks:

- Fruits — March and October.
- Meat — November and December.

However, these patterns are not strong enough to confirm regular seasonality.

## Business Recommendations

Based on the findings, several areas could be worth further investigation:

1. **Focus on profitable categories.** Explore opportunities to grow Clothes and Cosmetics, as they show strong profitability.

2. **Review pricing and costs.** Office Supplies and Meat generate large revenue but have relatively low profit margins. Even small improvements could have a significant financial impact.

3. **Improve shipping processes.** Investigate longer shipping times in Eastern Europe and Western Asia, especially in Hungary, Georgia, Austria, and Slovakia.

4. **Review high-priority order handling.** Since priority orders do not receive a clear shipping advantage, the current process may need improvement.

5. **Reduce dependence on individual categories.** Major profit declines in 2013 and 2016 were strongly connected to the performance of specific product categories.

6. **Maintain both sales channels.** Online and Offline channels deliver similar results, so both remain important to the business.

7. **Improve data quality.** Investigate why some orders have missing country codes to make geographic reporting more reliable.

## Project Limitations

A few limitations should be considered when interpreting the results:

- Shipping time measures the period between order placement and shipment, not the actual delivery to the customer.
- Country-level shipping averages are based on relatively small samples of 18–30 orders.
- The analysis identifies relationships and patterns but does not establish cause-and-effect connections.
- The 2017 data covers only part of the year, so annual comparisons should be treated carefully.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Skills and Techniques

This project demonstrates practical experience with:

- Exploratory Data Analysis (EDA)
- Data cleaning and validation
- Missing value treatment
- Duplicate detection and data standardization
- Merging multiple datasets
- Feature engineering
- Business KPI calculation
- Data aggregation and segmentation
- Statistical analysis and hypothesis testing
- ANOVA and Kruskal-Wallis tests
- Pearson correlation
- Chi-square test
- Time-based analysis
- Data visualization
- Business insights and recommendations

## Final Summary

This analysis helped identify the main factors behind the company's sales and profitability.

The results show that high revenue does not always lead to high profit, both sales channels have similar performance, and geographic differences affect shipping times.

The analysis also highlighted several opportunities to improve profitability, shipping operations, and data quality.

Overall, the project demonstrates how Python and statistical methods can be used to turn raw sales data into useful business insights.

