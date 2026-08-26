# Global Economic Growth & Human Development Dashboard

## 📊 Project Overview

This project is my **Week 8 Final Data Analytics Capstone Project** completed as part of my internship with **AnalystLab Africa**.

The project analyzes economic growth and human development across **8 selected countries from 2000–2024** using data from the **World Bank World Development Indicators (WDI)**.

The analysis focuses on economic performance, health outcomes, and digital development using an interactive dashboard developed in **Microsoft Power BI**.

---

## 🎯 Project Objective

The objective of this project is to compare economic and human-development trends across selected countries and identify significant patterns, disparities, and changes over time.

The analysis focuses on the following questions:

* How has GDP per capita changed across the selected countries?
* How has GDP growth fluctuated between 2000 and 2024?
* Which countries have the highest and lowest life expectancy?
* How has internet adoption progressed across the selected countries?
* What major economic, health, and digital-development disparities exist between the countries?

---

## 🌍 Countries Analyzed

The analysis covers the following eight countries:

* Brazil
* China
* Ghana
* India
* Japan
* Nigeria
* Portugal
* South Africa

---

## 📌 Key Indicators

Four World Bank development indicators were selected:

| Indicator                                        | World Bank Code     |
| ------------------------------------------------ | ------------------- |
| GDP per capita (current US$)                     | `NY.GDP.PCAP.CD`    |
| GDP growth (annual %)                            | `NY.GDP.MKTP.KD.ZG` |
| Life expectancy at birth, total (years)          | `SP.DYN.LE00.IN`    |
| Individuals using the Internet (% of population) | `IT.NET.USER.ZS`    |

---

## 🗂️ Data Source

**World Bank – World Development Indicators (WDI)**

The original dataset covers a large number of countries, territories, development indicators, and annual observations.

For this project, the data was filtered to the selected countries, indicators, and the **2000–2024** analysis period.

Although the source data extended to 2025, 2025 was excluded from the final analysis because observations were incomplete across the selected indicators.

---

## 🧹 Data Cleaning & Transformation

Data cleaning and transformation were performed using **Power Query in Microsoft Power BI**.

Major steps included:

* Filtering the dataset to four relevant development indicators
* Selecting eight countries for comparative analysis
* Removing regional aggregates and unnecessary countries
* Restricting the analysis period to 2000–2024
* Unpivoting year columns to transform the dataset from wide to long format
* Renaming and standardizing columns
* Assigning appropriate data types
* Assessing missing observations
* Checking for duplicate country-indicator-year records
* Validating the final analytical dataset

The final cleaned dataset contained **800 observations**:

**8 Countries × 4 Indicators × 25 Years = 800 Records**

---

## 📊 Power BI Dashboard

The interactive Power BI dashboard contains:

### KPI Cards

* GDP per Capita
* GDP Growth (%)
* Internet Usage (%)
* Life Expectancy (Years)

### Interactive Filters

* Country
* Year

### Visualizations

1. GDP per Capita Trend by Country (2000–2024)
2. GDP Growth Trend by Country (2000–2024)
3. Life Expectancy by Country
4. Internet Usage by Country

The dashboard enables users to explore long-term trends and compare economic, health, and digital-development outcomes across the selected countries.

---

## 🔍 Key Findings

* **Japan recorded the highest life expectancy in 2024 at approximately 84.04 years**, while **Nigeria recorded the lowest at approximately 54.64 years**.
* **China recorded the highest internet usage in 2024 at approximately 92.00%**, while **Nigeria recorded the lowest at approximately 41.21%**.
* Considerable GDP-per-capita disparities exist across the selected countries, demonstrating different levels of economic development.
* GDP growth was significantly more volatile than the other development indicators.
* A major economic downturn was visible around **2020**, followed by varying levels of economic recovery.
* Significant disparities remain in economic prosperity, health outcomes, and digital development across the selected countries.

---

## 💡 Recommendations

* Strengthen healthcare investment in countries with comparatively low life expectancy.
* Expand affordable broadband infrastructure and digital access in countries with lower internet penetration.
* Promote inclusive economic-growth policies that translate economic progress into improved living standards.
* Strengthen economic resilience and diversification to reduce vulnerability to major global shocks.
* Continuously monitor economic and human-development indicators to support evidence-based policymaking.

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **World Bank World Development Indicators (WDI)**
* **GitHub**

---

## 📁 Repository Contents

This repository contains:

* Power BI dashboard (`.pbix`)
* Final project report (`.pdf`)
* Dashboard screenshot (`.png`)
* Project documentation (`README.md`)

> **Note:** The original World Bank WDI CSV dataset is not included in this repository due to its large file size. The data can be obtained from the World Bank World Development Indicators database.

---

## 👤 Author

**Egbetola Olanrewaju Emmanuel**

Data Analytics Intern – AnalystLab Africa

**Project:** Week 8 Final Data Analytics Capstone Project
