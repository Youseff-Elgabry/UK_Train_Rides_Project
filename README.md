# UK Train Rides Project — (Railway Intelligence)

Final project for **DEPI (Professional Data Analyst Track)**.

## Overview
**Railway Intelligence** (hosted in `UK_Train_Rides_Project`) is an end-to-end Data Analytics, Business Intelligence, Forecasting, and Travel Companion solution. It analyzes 31,653 UK railway journey records (January 1 – April 30, 2024) enriched with station coordinates, historical daily weather data via Open-Meteo APIs, and nearby station points of interest, modeled in SQL Server (`Railway_UK`) and visualized in **Microsoft Power BI** alongside the **Railway Companion** web application.

## Repository Structure
- `Clean_Data/` — Cleaned and enriched datasets prepared for analysis, modeling, and reporting:
  - `Railway_Cleaned.csv`
  - `Stations.csv`
  - `Weather.csv`
  - `uk_stations_nearby_places.csv`
- `Dashboard/` — Power BI report file (`Rail_Intelligence_Dashboard.pbix`).
- `Documentation/` — Project documentation, full reports, visual infographics, and phase deliverables:
  - `Railway_Intelligence_Full_Project_Documentation.pdf`
  - `Railway_Intelligence_Full_Project_Documentation_Arabic.pdf`
  - `Railway_Intelligence_Infographic.png`
  - `Railway_Intelligence_Infographic.svg`
  - `Railway_Intelligence_Phase1_Deliverables_1-3.pdf`
  - `Railway_Intelligence_Phase2(System Analysis & Design).pdf`
- `Python_Scripts/` — Automated data enrichment and extraction scripts:
  - `fetch_stations_open_meteo.py` — Fetches station coordinates via the Open-Meteo Geocoding API, exports `Stations.csv`, and loads SQL Server (`Railway_UK` with CSV fallback).
  - `fetch_weather_open_meteo.py` — Fetches historical daily weather data via the Open-Meteo Archive API, exports `Weather.csv`, and loads SQL Server.
  - `scrap_nearby_places.py` — Collects nearby points of interest around stations (`uk_stations_nearby_places.csv`).
- `Raw_Data/` — Original raw dataset (`railway.csv`).
- `SQL/` — SQL Server scripts for data cleaning and dimensional modeling:
  - `SQLQuery1(railway_cleaning).sql`
  - `SQLQuery2(Model).sql`
- `railway-companion/` — Machine learning forecasting notebooks, saved models, forecast outputs, and static travel companion web app:
  - `data/` — Input datasets (`Railway_Cleaned.csv`, `Stations.csv`, `Weather.csv`, `category_groups.csv`, `groups.csv`, `uk_stations_nearby_places.csv`).
  - `models/` — Trained forecasting model artifact (`forecast_model.pkl`).
  - `outputs/` — Generated forecast and model comparison CSVs (`daily_actual_and_forecast.csv`, `model_comparison.csv`, `q1_may_2024_totals.csv`, `q1_monthly_totals_with_may.csv`, `q2_may_2024_daily_forecast.csv`, `q3_ticket_class_demand.csv`).
  - `website/` — Static web interface (`index.html`, `app.js`, `data.js`, `style.css`, `uk.js`).
  - `01_forecasting.ipynb` — May 2024 demand, revenue, and ticket class forecasting workflow.
  - `02_recommender.ipynb` — Route, booking lead-time, layover, and place recommendation logic exporting `website/data.js`.

## Data Model & Tools
- **Database & Star Schema:** SQL Server (`Railway_UK`) modeled via `SQLQuery2(Model).sql` (`dim_station`, `fact_journey`, and `fact_weather_daily`).
- **Business Intelligence:** Microsoft Power BI (`Dashboard/Rail_Intelligence_Dashboard.pbix`).
- **Programming & ML Stack:** Python (`pandas`, `numpy`, `pyodbc`, `requests`, `scikit-learn`) and Jupyter Notebooks.
- **Web Frontend:** HTML, CSS, and JavaScript (`railway-companion/website/`).

## Notes
- Update local file paths and SQL Server connection settings (`SERVER` / `DATABASE`) if running the scripts on another machine.
- Run `01_forecasting.ipynb` before `02_recommender.ipynb` if regenerating forecast outputs or `website/data.js`.
