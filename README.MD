# 🌍 WHO COVID-19 Regional Analysis Dashboard

### 📊 Overview
This project explores **global COVID-19 trends** using WHO data.  
It analyzes the relationships between countries, deaths, recoveries, and weekly changes in infection dynamics — helping to identify which regions experienced the **highest growth or decline patterns** over time.

---

## 🎯 Objectives

1. **Country and Deaths:**  
   Compare total deaths across all countries to identify the most affected nations.

2. **New Deaths and New Recoveries:**  
   Examine recent trends in new deaths vs. recoveries to understand global improvement or decline.

3. **Active Cases by Country:**  
   Find which countries currently have the **highest active case count**.

4. **1-Week % Change by WHO Region:**  
   Visualize short-term fluctuations across WHO regions to see where the situation changed most rapidly.

5. **Identify Regions with the Highest Weekly Growth:**  
   Determine which WHO region shows the **fastest 1-week percentage growth** in cases or deaths.

---

## 📈 Key Findings

| Objective | Insight |
|:-----------|:--------|
| 1 | 🇧🇷 **Brazil** recorded the highest total deaths among all countries. |
| 2 | 📉 Global trend shows **reducing deaths** and 📈 **increasing recoveries**, indicating gradual improvement. |
| 3 | ⚠️ **Brazil** also leads in **active cases**, showing persistent spread. |
| 4 | 🌏 **South-East Asia** displayed the **largest week-to-week changes**, showing unstable trends. |
| 5 | 🌍 **Africa** shows moderate growth, while **Europe** exhibits the lowest weekly increase (better control). |

---

## 🧮 Methods & Visualizations

| Step | Technique | Purpose |
|:------|:-----------|:---------|
| 🧹 **Data Cleaning** | `pandas` | Handle missing values, convert dates, and ensure numeric consistency |
| 📊 **EDA** | `groupby()`, `mean()`, `sum()` | Explore core statistics by country and region |
| 🎨 **Visualization** | `seaborn`, `matplotlib` | Plot regional and country-level comparisons |
| 🔍 **Comparative Analysis** | `barplot`, `boxplot`, `lineplot` | Identify patterns and anomalies |

---


🧠 Insights Summary
The Americas (especially Brazil) remain heavily impacted with high deaths and active cases.

The global death rate is decreasing, while recoveries continue to rise, signaling better control and healthcare response.

South-East Asia demonstrates volatility — major week-to-week changes.

Africa and Europe show contrasting patterns — Africa’s growth is modest, Europe’s is minimal.

🧰 Tools Used
Python 🐍

Pandas – Data analysis

Seaborn / Matplotlib – Visualization

Jupyter Notebook / VSCode – Interactive environment

📦 Dataset
Source: WHO Global Health Data

Columns: Country, WHO Region, Deaths, New deaths, New recovered, Active cases, 1 week % increase, etc.


👤 Author
Shahal
📧 Passionate Data Analyst exploring real-world health insights through data.

