
# 🇮🇳 India Economic Analysis: Before vs After 2014

##  Project Overview

This project analyzes India’s economic and social development using World Bank data.
The main objective is to compare trends **before 2014 and after 2014** using:

* GDP per capita (current US$)
* Life expectancy at birth (years)

The analysis explores whether there is a noticeable structural shift in India’s growth trajectory around 2014.


## Data Source

Data was obtained from:

* World Bank – World Development Indicators

  * GDP per capita (Indicator: NY.GDP.PCAP.CD)
  * Life expectancy at birth (Indicator: SP.DYN.LE00.IN)

The dataset covers multiple decades (1960–recent available year).

---

##  Tools Used

* Python
* Pandas (Data cleaning & transformation)
* Matplotlib (Visualization)
* Jupyter Notebook


##  Project Structure

india-economic-analysis/
│
├── data/
│   ├── GDP_per_capita_worldbank.csv
│   ├── Life_expectancy_worldbank.csv
│
├── india_analysis.ipynb
└── README.md




##  Data Processing Steps

1. Loaded World Bank CSV files.
2. Removed unnecessary metadata columns.
3. Converted year columns into long format using `melt()`.
4. Merged GDP and life expectancy datasets.
5. Filtered India-only data.
6. Split dataset into:

   * Before 2014
   * After 2014
7. Created visual comparisons using line plots.


##  Key Findings

###  GDP Per Capita

* India shows steady growth before 2014, particularly after economic liberalization and the 2000s expansion phase.
* Post-2014 growth continues but displays more short-term fluctuations.
* Significant disruptions are visible during:

  * Demonetization (2016)
  * GST implementation (2017)
  * COVID-19 pandemic (2020)
* Despite volatility, long-term growth remains upward.

###  Life Expectancy

* Life expectancy steadily improves across both periods.
* Unlike GDP, it does not show major short-term shocks.
* This indicates structural improvements in healthcare, sanitation, and public welfare.



##  Interpretation

The data does not show a dramatic structural break in 2014.
Instead, it suggests that India’s development trajectory is part of a long-term economic transformation influenced by policy decisions, demographic factors, and global events.

Economic growth appears gradual and cumulative rather than sharply divided by political timelines.



## Example Visualizations

* GDP per capita trend (Before vs After 2014)
* Life expectancy trend comparison
* 2014 vertical split marker



##  Possible Extensions

* Add GDP growth rate (year-over-year % change)
* Perform correlation analysis between GDP and life expectancy
* Compare India with China and the United States
* Create an interactive Tableau dashboard



##  Conclusion

India’s economic and social progress reflects long-term structural development rather than a single turning point. While post-2014 years show greater short-term volatility, the broader growth trajectory remains positive.

This project demonstrates how data visualization can help examine policy narratives using objective economic indicators.
