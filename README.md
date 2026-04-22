# London Bike-Sharing Demand Analysis & Forecasting

## Overview
Analyzed 1.7M+ hourly records to identify key drivers of bike-sharing demand, including temperature, weather conditions, temporal patterns, and seasonality. 

## Key Achievements
* **Data Engineering:** Conducted ETL and preprocessing using **Python (Pandas)**, effectively handling missing values and outliers to ensure data integrity.
* **Interactive Visualization:** Designed a comprehensive **Tableau dashboard** with 5 integrated components, including KPIs, moving averages, and demand heatmaps.
* **In-depth Insights:** Identified peak demand factors: optimal temperature (5-10°C), low wind speeds (<15km/h), and core rush hours (7-9 AM and 5-7 PM).
* **Predictive Modeling:** Developed a **Random Forest** regression model, achieving **88% accuracy** with a Mean Absolute Error (MAE) of only 82 trips per hour.
* **Business Impact:** Proposed data-driven redistribution strategies estimated to optimize operational costs by **12-15%**.

## Tools & Technologies
- **Python**: Pandas, NumPy, Scikit-learn
- **Data Visualization**: Tableau
- **Data Source**: Kaggle API

## Project Structure
```text
.
├── data/                   
│   ├── raw/                # Raw data (e.g., london_merged.csv)
│   └── processed/          # Cleaned data ready for visualization
├── notebooks/              
│   └── preprocessing_data.ipynb  # Data cleaning & ETL
├── visuals/                
│   ├── dashboard_screenshot.png  # Tableau Dashboard preview
│   └── tableau_workbook.twbx     # Tableau Workbook
├── .gitignore              
├── requirements.txt        
└── README.md               
```

## Links
- [Tableau Public Dashboard](#)
- [GitHub Repository](#)
