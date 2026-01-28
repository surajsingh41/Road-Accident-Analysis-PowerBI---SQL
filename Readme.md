# Road Accident Analysis Dashboard – Power BI

## Project Overview
This project analyzes road accident data to identify patterns, severity levels, and contributing factors that impact road safety.  
The analysis focuses on casualties, accident severity, vehicle types, road conditions, and environmental factors, and is presented through an interactive Power BI dashboard.

The objective of this project is to provide data-driven insights that can help understand accident trends and support decision-making related to road safety improvements.

---

## Tools & Technologies Used
- Microsoft Power BI
- SQL (for data analysis and KPI calculations)
- Excel / CSV Dataset (source data)

---

## Key KPIs Analyzed
- Total Casualties (Current Year)
- Total Accidents (Current Year)
- Fatal, Serious, and Slight Casualties
- Casualties by Vehicle Type
- Casualties by Road Type
- Urban vs Rural Casualty Distribution
- Day vs Night Casualty Percentage
- Top Locations by Casualties

---

## Dashboard Highlights
The Power BI dashboard includes:
- Year-wise and month-wise casualty trends
- Accident severity analysis
- Vehicle category impact on casualties
- Road type and light condition analysis
- Urban vs rural casualty comparison
- High-risk locations based on casualty count

Screenshots of the dashboard pages are available in the `screenshots/` folder.

---

## SQL Queries Documentation
The SQL queries used for this analysis are documented separately.

**Location:**
`sql/road_accident_queries.docx`

These queries were used to:
- Calculate key performance indicators (KPIs)
- Classify accident severity levels
- Group vehicle types into analytical categories
- Generate percentage-based insights
- Validate measures used in the Power BI dashboard

---

## Data Source
The dataset used in this project is a road accident dataset for the year 2022.  
The data is used strictly for analytical and educational purposes.

---

## How to Use This Project
1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Review dashboard pages and interact with filters to explore insights.
4. Refer to the SQL documentation for detailed query logic.

---
```
## Project Structure

Road-Accident-Analysis-PowerBI/
│
├── Road_Accident_Analysis.pbix
├── README.md
│
├── sql/
│ └── road_accident_queries.docx
│
├── screenshots/
│ └── dashboard_images.png
│
└── data/
└── data_source_info.txt
```


---

## Notes
- The analysis year is fixed to 2022 for consistency across KPIs.
- The Power BI file contains all calculated measures and visuals.
- The SQL document serves as a detailed reference for backend analysis logic.

---
