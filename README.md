# Global Product Sales: Exploratory Data Analysis

This project is an exploratory data analysis of retail sales data from **January 2010 to July 2017**. The goal was to combine three data tables, fix data quality issues, check key business metrics across products and regions, test hypotheses about shipping speed, and give practical recommendations for the business.

- **Tech Stack:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `SciPy`), Google Colab
- **Notebook Language:** Ukrainian

---

## Summary & Key Metrics

Over 7.5 years, the company earned more than **1.7B** in revenue with an average profit margin of almost **30%**. Most sales come from Europe, while Online and Offline channels bring almost the same amount of money.

| Metric | Value |
| :--- | :--- |
| **Total Orders** | 1,330 |
| **Total Revenue** | 1,704.6M *(conventional units)* |
| **Total Cost** | 1,202.7M |
| **Total Profit** | 501.8M |
| **Overall Profit Margin** | 29.4% |
| **Total Units Sold** | 6.59M |
| **Countries Covered** | 45 countries |
| **Avg. Order-to-Ship Time** | 24.8 days |

---

## Dataset & Data Preparation

The analysis uses three connected tables (`1,330` orders in total):
- **`events.csv`**: Order details, including order and ship dates, priority, sales channel, units sold, price, and cost.
- **`products.csv`**: Product list with `12` categories (joined via `Product ID` → `products.id`).
- **`countries.csv`**: List of `249` countries with their regions and sub-regions (joined via `Country Code` → `countries.alpha-3`).

### Data Cleaning
Before doing any calculations or statistical tests, several data problems were fixed so that **all 1,330 orders** were saved without missing values:
1. **Kept Orders with Missing Countries:** Saved `82` orders (`6.17%` of total) that had no country code by marking them as `Unknown`, because they represent about `103M` in revenue.
2. **Fixed Namibia & Antarctica:** Restored Namibia’s country code (`"NA"`), which `pandas` mistakenly read as a missing value (`NaN`), and put Antarctica into the `Other` region.
3. **Filled Missing Values & Removed Hidden Duplicates:** Filled `2` missing values in `Units Sold` using the median for each product category; removed extra spaces in `Order Priority` and unified letter case in `Sales Channel` to fix hidden duplicates.
4. **Created New Columns:** Converted date text into `datetime` format and calculated `Revenue`, `Cost`, `Profit`, `Profit Margin`, `Shipping Days`, `Year`, `Month`, and `Weekday`.

---

## Main Findings

### 1. Product Performance & Profit
- **Sales vs. Profit Leaders:** **Office Supplies** brings the highest revenue (~`402M`, or `24%` of total sales) and the most units sold (~`618K` units), but **Cosmetics** makes the most profit (`92.7M`), followed by **Office Supplies** (`78.0M`) and **Household** (`73.0M`).
- **Big Differences in Margin:** **Clothes** has the highest margin at `67.2%`—almost 5 times higher than **Meat** (`13.6%`). At the same time, **Beverages** and **Fruits** sell in large quantities (~`600K` units each) but bring very little profit.

### 2. Geography
- **Europe Leads:** Europe generates about `88%` of all orders and revenue, and around `449M` in profit. **Southern Europe** is the top sub-region (`166.7M` profit).
- **Top Countries:** The most profitable countries are **Andorra** (`15.4M`), **Ukraine** (`14.8M`), and **Malta** (`14.6M`).
- **Missing Country Data:** Orders marked as `Unknown` brought about `103M` in revenue, which shows how important it is to collect complete country data.

### 3. Online vs. Offline Channels
- **Almost Equal Results:** Offline (`874M` revenue / `51%`, `254M` profit) and Online (`830M` revenue / `49%`, `248M` profit) perform almost equally well.
- **Slightly Better Margin Online:** Online sales have a slightly higher profit margin than Offline (`29.9%` vs. `29.0%`).

### 4. Shipping Time & Statistical Tests
- **Differences by Product and Region:** On average, it takes `24.8 days` to ship an order—from `20.7 days` for **Personal Care** to `27.2 days` for **Cereal**. Differences between sub-regions are statistically significant (**ANOVA** $p = 0.0096$): **Eastern Europe** is the slowest (`27.0 days`), while **Northern Europe** is the fastest (`23.0 days`). By country, **Hungary** is the slowest (`32.6 days`) and **Croatia** is the fastest (`18.2 days`).
- **Order Priority Doesn't Work:** `Order Priority` has no real effect on shipping time ($p = 0.25$)—urgent orders do not ship faster.
- **No Connection to Profit:** The Pearson correlation between shipping time and profit is $r = 0.06$, meaning shipping speed does not affect how profitable an order is.

### 5. Trends Over Time & Seasonality
- **Up-and-Down Trend:** Sales do not grow steadily every year. Profit reached its peak in **2012** (`87.9M`), then dropped in **2013** (mostly due to lower Cosmetics sales) and in **2016** (mostly due to Office Supplies).
- **Growth in 2017:** The 2017 data ends on **July 23**. Compared to the same period in 2016, revenue grew by `19.6%` and profit increased by `13.6%`.
- **Days of the Week & Seasons:** **Friday** has the highest total profit (`79.2M`) and **Thursday** the lowest (`64.3M`), but a chi-square test ($p = 0.31$) shows this is likely just random variation. There is no clear seasonal pattern overall, only small local peaks for **Fruits** (March, October) and **Meat** (November–December).

---

## Business Recommendations

1. **Promote High-Margin Products:** Focus more marketing on high-margin categories like **Clothes** (`67.2%` margin) and **Cosmetics** instead of pushing only low-margin items.
2. **Review Prices and Costs for High-Volume Goods:** Check pricing and supplier costs for **Office Supplies** and **Meat**—because their sales volume is huge, even a small improvement will bring a lot of extra profit.
3. **Fix High-Priority Shipping:** Find out why urgent orders take the same `~24.8 days` to ship as regular ones ($p = 0.25$) and improve how priority orders are handled.
4. **Speed Up Shipping in Slow Regions:** Check logistics processes in **Eastern Europe** and **Western Asia**—especially in **Hungary**, **Georgia**, **Austria**, and **Slovakia**—to reduce shipping delays.
5. **Avoid Relying on One Category:** Balance sales across different product types, since past profit drops (in 2013 and 2016) happened when a single category performed poorly.
6. **Keep Investing in Both Channels:** Support both Online and Offline sales equally, as both channels perform strongly and bring nearly half of total profit each.
7. **Fix Missing Country Codes:** Update the order system so `Country Code` is always recorded, giving clear reporting on the `103M` currently marked as `Unknown`.

---

## Limitations

- **Shipping vs. Delivery:** `Shipping Days` shows only the time from order placement to dispatch, not final delivery to the customer.
