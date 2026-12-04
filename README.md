# 🌦️ Nairobi Weather Data Analysis

**An end-to-end beginner data science project using Python, Pandas and Matplotlib.**

## 📌 Project Overview

This project collects, cleans, analyzes and visualizes weather forecast data for Nairobi, Kenya, using the Open-Meteo API.

The objective is to demonstrate a practical data science workflow, starting with data collection and ending with statistical analysis and visualization.

## 🎯 Project Objectives

- Retrieve real-world weather data through an API.
- Organize data into structured datasets using Pandas.
- Inspect and clean data by identifying missing values and duplicate records.
- Perform exploratory data analysis (EDA).
- Calculate descriptive statistics.
- Visualize weather patterns and relationships.
- Export the processed dataset into CSV format.

## 🛠️ Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | API data collection |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Google Colab | Development environment |

## 📊 Dataset Description

The project uses seven days of hourly weather forecast data for Nairobi.

The dataset includes:

- Time
- Temperature (°C)
- Relative Humidity (%)
- Precipitation (mm)
- Wind Speed (km/h)

**Data Source:** [Open-Meteo API](https://open-meteo.com/)

*Note: This project uses forecast data, not historical observed weather records.*

## 🔍 Analysis and Visualizations

The project explores weather patterns through the following visualizations:

1. **Temperature Trends:** Examines hourly temperature variations.
2. **Rainfall Analysis:** Visualizes precipitation patterns.
3. **Humidity Trends:** Examines changes in relative humidity.
4. **Temperature vs Wind Speed:** Uses a scatter plot to explore the relationship between temperature and wind speed.

## 🧹 Data Processing

The workflow includes:

- Inspecting dataset structure and data types.
- Checking for missing values.
- Identifying and removing duplicate records.
- Converting timestamps into datetime format.
- Calculating descriptive statistics.

## 📈 Key Skills Demonstrated

- Python programming
- REST API integration
- Data acquisition
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Data visualization
- CSV data export

## 🚀 How to Run the Project

1. Open the Jupyter notebook in this repository.
2. Open it using Google Colab.
3. Run the notebook cells sequentially.
4. The notebook retrieves weather data from the Open-Meteo API.
5. Explore the analysis and visualizations.

Required libraries:

```python
pip install requests pandas matplotlib
```

## 📁 Project Files

- `nairobi_weather_analysis.ipynb` – Python notebook containing the complete workflow.
- `nairobi_weather.csv` – Exported weather dataset.
- `images/` – Project visualization screenshots.

## ⚠️ Limitations

- The analysis is based on forecast data available at the time of collection.
- Forecast values may change as weather predictions are updated.
- The findings should not be interpreted as historical weather observations.

## 👨‍💻 Author

**Phillip**

Applied Statistics and Data Science Student

*Building practical skills in Python, Data Science, Artificial Intelligence and Machine Learning.*

---

**Project 01 | Beginner Data Science Portfolio | 2026**
