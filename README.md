# Data-Analysis-of-the-Products-Sales
# Sales, Profitability & Logistics Performance Analysis (2010–2017)

End-to-end exploratory and statistical data analysis in Python using **Google Colab** evaluating **1,330 orders** (**6.59M units**) across **45 countries** from **January 2010 to July 2017**, covering revenue and profit dynamics, product margins, sales channels, regional performance, shipping lead times (`ship_days`), and seasonality.

---

## Executive Summary

* **Overall Scale & Profitability (Jan 2010 – Jul 2017):** Total revenue reached **1,704.56M** against **1,202.73M** in costs, generating **501.83M** in total profit (**29.44%** weighted profit margin) across **1,330 orders** and **6.59M units** *(currency is unspecified in the raw dataset; figures are reported in monetary units)*.
* **Historical Trajectory & Recent Momentum:** After profit peaks in **2012 (87.88M)** and **2014 (71.58M)**, profit dipped in **2013 (53.39M)**—a **−102.52M** revenue drop driven **41%** by lower *Cosmetics* sales—and in **2016 (57.77M)**, where a **−36.43M** revenue drop was **87.6%** driven by *Office Supplies* returning to baseline after its 2015 peak. In **H1 2017**, performance rebounded with **+19.55% YoY revenue growth** and **+13.62% YoY profit growth** compared to H1 2016.
* **Balanced Channels & Core European Footprint:** *Offline* (**667 orders**, **253.86M** profit) and *Online* (**663 orders**, **247.97M** profit) are nearly evenly split. **Europe** accounts for **87.67% of orders** and **448.95M in profit**, led by **Southern Europe** (**413 orders**, **166.69M** profit) and top individual markets including **Andorra (15.41M)**, **Ukraine (14.80M)**, and **Malta (14.61M)**.

---

## Tech Stack & Methodology

* **Environment:** Google Colab / Jupyter Notebook (Python)
* **Analytical Techniques:**
  * Revenue, cost, profit, and weighted margin calculations across categories, channels, regions, and time periods
  * Correlation analysis (`Pearson r`), parametric (`ANOVA`) and non-parametric (`Kruskal-Wallis`) hypothesis testing on shipping lead times (`ship_days`)
  * Chi-square testing for order distribution across days of the week and temporal/seasonal trend checks

---

## Key Findings

### 1. Product Portfolio, Channels & Geography
* **Profit vs. Margin Trade-Off:** *Cosmetics* (**92.72M** profit, **39.77%** weighted margin) and *Office Supplies* (**77.98M** profit, **19.39%** weighted margin) lead in absolute profit contribution. However, *Office Supplies* and *Meat* (**13.56%** weighted margin) operate on higher volume with lower margins, whereas *Clothes* achieves a **67.20%** weighted margin (**4.96x** higher than *Meat* and **1.69x** higher than *Cosmetics*; *Cosmetics* is **2.93x** higher than *Meat*).
* **Channels & Regions:** *Offline* and *Online* channels deliver comparable order counts and profits. **Europe** drives **87.67%** of orders and **448.95M** in profit, with **Southern Europe** (**413 orders**, **166.69M** profit) standing out as the top subregion.

### 2. Logistics & Time Patterns
* **Shipping Lead Time (`ship_days`):** Average time from order to shipment is **24.78 days** and shows virtually no correlation with profit ($r = 0.06$). Differences between *Online* (**24.47 days**) and *Offline* (**25.08 days**) or priority levels *C* (**23.69 days**) vs. *M* (**25.84 days**, ANOVA $p = 0.253$) are not statistically significant.
* **Subregional Lead-Time Differences:** Differences across subregions are statistically significant (ANOVA $p = 0.0096$; Kruskal-Wallis $p = 0.0096$). **Eastern Europe (26.96 days)** and **Western Asia (26.09 days)** experience longer pre-shipment lead times than **Northern Europe (23.02 days)**.
* **Day-of-Week & Seasonality:** Order volume is statistically uniform across days of the week ($\chi^2 = 7.07$, $p = 0.31$). Across full years (2010–2016), there is no strong systemic seasonality, though localized demand spikes appear in specific windows (such as *Fruits* in March and October, and *Meat* in November–December).

---

## Hypotheses & Business Recommendations

1. **Test Growth Potential in High-Margin Categories:** Evaluate price/demand elasticity and test increased marketing investment for **Clothes (67.20% margin)** and **Cosmetics (39.77% margin)** to see if scaling high-margin categories grows net profit faster than pushing lower-margin lines like **Meat (13.56% margin)**.
2. **Investigate Longer Lead Times in Eastern Europe & Western Asia:** Audit order-to-dispatch workflows for higher-`ship_days` markets (such as **Hungary, Georgia, Austria, and Slovakia**) and review handling SLAs for **Critical (C)** priority orders, which currently do not show a statistically significant lead-time advantage.
3. **Audit Missing Country Codes:** Investigate data collection and export pipelines to identify why **82 orders (6.17%)** lack a `Country Code`, and restore complete geographic coverage in reporting.
