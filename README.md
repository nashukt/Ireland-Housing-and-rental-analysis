# Ireland Housing & Rental Market Analysis

## 📌 Project Overview
Housing affordability is one of the biggest economic challenges in Ireland.  
This project analyzes rental prices and income levels across Irish counties to assess rental affordability and identify regions under housing stress.

The analysis uses official public data from Irish government sources and focuses on business-ready insights rather than academic analysis.

---

## 🎯 Objectives
- Analyze average rental prices by county and time
- Compare rent levels with average income
- Measure rental affordability using Rent-to-Income ratio
- Identify counties with high affordability risk
- Track rent growth trends over time

---

## 🗂️ Data Sources
- **Residential Tenancies Board (RTB)** – Rent Index (Quarterly)
- **Central Statistics Office (CSO) Ireland** – Average Earnings

All datasets were cleaned, standardized, and modeled using a star schema.

---

## 🏗️ Data Model
- `fact_rent` – Average rent by county, quarter, and property type
- `dim_county` – County and regional mapping
- `dim_date` – Quarter and year details
- `dim_income` – Average monthly income by county and year
- `dim_property_type` – Property categories

---

## 🔑 Key Metrics (KPIs)
- Average Monthly Rent (€)
- Average Monthly Income (€)
- Rent-to-Income Ratio (%)
- Year-over-Year Rent Growth (%)
- Affordability Status (Affordable / Unaffordable)

> Rent above 30% of income is considered unaffordable.

---

## 📊 Key Insights
- Dublin consistently shows the highest rent-to-income ratio.
- Several non-Dublin counties show rapidly increasing rent growth.
- In many regions, rent growth has outpaced income growth.
- Rental affordability pressure has increased post-2021.

---

## 🧠 Tools & Technologies
- SQL (PostgreSQL)
- Power BI
- Excel (initial data inspection)

---

## 📁 Repository Structure
