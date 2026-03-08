# Energy Consumption Forecasting using Machine Learning

## Overview

This project analyses historical electricity consumption data and builds a forecasting model to predict future energy demand. The objective is to identify energy usage patterns and develop a machine learning model that can support energy planning and demand management.

Time-series features such as hour, day of week, month, and year are engineered to capture seasonal and cyclical patterns in electricity consumption.

---

## Dataset

The dataset contains hourly electricity consumption data.

**Key Columns**

* Datetime – Timestamp of energy consumption
* PJME_MW – Electricity consumption measured in megawatts

Source: PJM Energy Consumption Dataset

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab / Jupyter Notebook

---

## Project Workflow

### 1. Data Loading and Cleaning

* Imported the dataset using Pandas
* Converted the Datetime column into a proper datetime format
* Set the Datetime column as the time index

### 2. Exploratory Data Analysis

Visualized energy consumption patterns over time to identify trends and seasonality.

Key Visualisations:

* Energy Consumption Over Time
* Average Energy Consumption by Hour

These visualisations help identify peak demand periods and cyclical usage patterns.

### 3. Feature Engineering

Time-based features were created from the timestamp to help the forecasting model understand temporal patterns:

* Hour of the day
* Day of the week
* Month
* Year

### 4. Model Development

A **Random Forest Regressor** model was trained to predict energy consumption using the engineered time-based features.

Features used:

* Hour
* Day of Week
* Month
* Year

### 5. Model Evaluation

Model performance was evaluated using **Mean Absolute Error (MAE)** to measure prediction accuracy.

### 6. Forecast Visualisation

A comparison plot was created to visualize:

* Actual energy consumption
* Predicted energy consumption

This helps assess how closely the model follows real demand patterns.

---

## Key Insights

* Energy demand follows strong daily and seasonal cycles.
* Electricity consumption is lowest during early morning hours.
* Demand increases throughout the day and typically peaks in the evening.
* Machine learning models can capture these patterns and provide reasonable forecasts for future energy demand.

---

## Project Structure

```
energy-consumption-forecasting
│
├── energy_consumption_forecasting.ipynb
├── PJME_hourly.csv
└── README.md
```

---
