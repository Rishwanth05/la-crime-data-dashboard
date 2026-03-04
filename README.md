# Los Angeles Crime Data Analysis (2020–Present) — Dash Dashboard

An interactive dashboard project that analyzes **Los Angeles Police Department (LAPD) crime data from 2020 to present**, including trends over time, victim profile insights, weapon usage, and geo-based visualization using Dash + Plotly.

## Project Highlights
- Data cleaning and preprocessing (dates, time, null handling, standardizing columns)
- Crime trends by:
  - Year / Month
  - Day of week
  - Hour of day
- Victim profile analysis:
  - Victim sex, age distribution
  - Victim demographics (where available in dataset)
- Weapon and severity analysis:
  - Weapon categories
  - Severity mapping (Part 1 vs Part 2 crimes where applicable)
- Geo visualization:
  - Heatmap / map-based crime distribution using latitude & longitude
- Built with **Dash** and **Plotly** for interactive filtering and charts

---

## Dataset
This project uses the public dataset:
**“Crime Data from 2020 to Present”** (City of Los Angeles Open Data portal).

> Note: The dataset is large, so it is **not included in this repo**.

##  Instructions
1. Download the CSV from the LA City Open Data portal (search the dataset name).
2. Place it in the project folder (or inside a `data/` folder).
3. Update the notebook path if needed:
   ```python
   df = load_and_clean_crime_data("Crime_Data_from_2020_to_Present.csv")

# Tech Stack
Python
Pandas, NumPy
Dash
Plotly

# Author
Rishwanth Reddy Adamala
MS computer science
university of central missouri