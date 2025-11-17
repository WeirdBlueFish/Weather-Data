# 🌤️ Ahvaz Weather Analysis & Visualization (2020-2025)

A data analysis project that fetches historical weather data for **Ahvaz, Iran** via API, processes it for insights, and provides clothing recommendations based on temperature trends.

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Library](https://img.shields.io/badge/Library-Pandas%20|%20Seaborn-orange)

## 📌 Overview
This project focuses on analyzing weather patterns in Ahvaz, known for its extreme temperatures. By leveraging the Open-Meteo API, it retrieves daily weather data, converts dates to the Persian Calendar (Jalali), and visualizes temperature distributions to identify heatwaves and seasonal shifts.

## 📊 Key Features
- **Automated Data Fetching:** Retrieves up-to-date data using `Open-Meteo API` (No manual CSV download required).
- **Data Cleaning & Processing:** Handles missing values and identifies temperature outliers (extreme heat).
- **Localization:** Converts Gregorian dates to **Solar Hijri (Shamsi)** using `jdatetime` for local reporting.
- **Feature Engineering:** Implements a logic-based **"Clothing Recommendation System"** column.
- **Advanced Visualization:** Includes Heatmaps and Boxplots to showcase temperature trends.

## 📷 Visualizations
### Annual Temperature Heatmap
![Heatmap](/images/Ahvaz_Weather_Heatmap.png)
*A calendar heatmap showing daily maximum temperatures. The red zones indicate extreme heatwaves.*

## 🛠️ Tech Stack
- **Python** (Core Language)
- **Pandas & NumPy** (Data Manipulation)
- **Seaborn & Matplotlib** (Data Visualization)
- **Requests** (HTTP Library for API)
- **Jdatetime** (Date Conversion)

Bash
pip install -r requirements.txt
Run the analysis notebook:

Bash
jupyter notebook notebook/weather_analysis.ipynb
💡 Insights & Findings
Hottest Day: The temperature reached a peak of [51.6]°C on [Mordad].

Heatwaves: Sustained temperatures above 50°C were observed primarily in the months of Tir and Mordad.

Diurnal Range: The largest difference between day and night temperatures occurs in late autumn.

📄 License
This project is open-source and available for educational purposes.