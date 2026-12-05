# Airline Flight Delay & Operational Performance Analysis

## Business Problem
Flight delays hurt operational efficiency and passenger satisfaction. Management needed to know which airlines, airports, routes and time periods were causing them.

## Project Workflow
1. *Requirements:* Wrote a Business Requirements Document (BRD) with objectives, KPIs and 15 business questions.
2. *Data Cleaning (Python, Pandas):* Cleaned about 435K flight records. Handled missing values, duplicates, invalid times and outliers.
3. *SQL Analysis (PostgreSQL):* Loaded the cleaned data and wrote SQL queries to answer all 15 business questions. Used minimum flight-count thresholds so small samples would not give misleading rankings.
4. *Dashboard (Power BI):* Built a 3-page dashboard (Overview, Delay Analysis, Efficiency Analysis) with slicers for month, day and hour.

## Key Insights
- Average departure delay is *13.84 min, but average arrival delay is only **4.34 min*.
- On-time performance is *69.3%* for departures and *83.3%* for arrivals, so flights recover some time in the air.
- Delays build up through the day.
- Carriers such as *F9* and *HA* have much higher arrival delays.
- *JFK* has the highest average departure delay among origin airports.

## Tools Used
- Python (Pandas)
- PostgreSQL
- Power BI

## Repository Files
| File | Description |
|------|-------------|
| [Flight_Data_Analysis_BRD.pdf](Flight_Data_Analysis_BRD.pdf) | Business Requirements Document |
| [flight_Data_Cleaning.ipynb](flight_Data_Cleaning.ipynb) | Data cleaning notebook (Python, Pandas) |
| [flight sql.csv](flight%20sql.csv) | Data used for SQL analysis |
| [flight bi.pbix](flight%20bi.pbix) | Power BI dashboard file |
| [Dashboard Screenshot](Screenshot%202026-12-04%20190511.pdf) | Dashboard preview |

## What I Learned
This project helped me practice the full analytics workflow: requirements, data cleaning, SQL analysis and dashboard storytelling.
