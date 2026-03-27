# 🛡️ Children’s Social Care Performance Analysis
**End-to-End Data Pipeline: Python ETL ➔ Power BI Executive Reporting**

## 📖 Project Overview
This project addresses the challenge of monitoring social care demand across 150+ UK Local Authorities. By integrating referral volumes with case duration metrics, this solution identifies operational bottlenecks and high-risk regions.

## 🛠️ Tech Stack
- **Python (Pandas):** Data cleaning, handling suppressed values ('c', 'x'), and merging datasets.
- **Power BI:** Interactive dashboard design and KPI development.
- **Data Source:** UK Government Open Data (Children's Social Care).

## 🚀 The Process
1. **Data Engineering (Python):** - Automated cleaning of numeric strings and handling of missing data.
   - Merged C1 (Referrals) and B4 (Case Duration) datasets.
   - Engineered a custom **Risk Flag** to isolate areas with Re-referrals >20% and Long Cases >30%.
2. **Business Intelligence (Power BI):** - Developed a high-density KPI dashboard for executive oversight.
   - Implemented horizontal benchmarking to improve readability of 150+ Local Authorities.

## 📊 Dashboard Insight
The analysis identified a significant correlation between extended case durations and increased re-referral rates, suggesting a need for targeted resource intervention in "high-risk" flagged regions.

![Dashboard Preview](dashboard_preview.png)

## 📁 Repository Structure
- `/notebooks`: Python ETL script for data processing.
- `/output`: Cleaned dataset used for the Power BI model.
- `/reports`: Final Dashboard in PDF and PBIX formats.