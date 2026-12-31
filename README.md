# 🚕 NYC Yellow Taxi Data Analysis

## 📌 Project Overview

This project analyzes New York City Yellow Taxi trip data for January 2025 using Python. The goal is to identify taxi demand patterns, understand trip characteristics, explore passenger and payment behavior, and detect data quality issues.

The analysis helps understand urban transportation trends and provides insights that can support better taxi fleet operations and dispatch strategies.

## 🎯 Project Objectives

- Analyze taxi trip distribution and travel patterns.
- Identify peak pickup hours and busiest days.
- Compare trip distance and trip duration.
- Identify popular pickup and drop-off locations.
- Analyze passenger counts and payment methods.
- Compare taxi vendors and rate codes.
- Detect outliers and data quality anomalies.

## 📂 Dataset Description

The dataset contains **3,475,226 rows and 20 columns**.

It includes information about:

- Pickup and drop-off date and time
- Passenger count
- Trip distance
- Pickup and drop-off location IDs
- Vendor ID
- Payment type
- Rate code
- Fare and additional charges

**Dataset period:** January 2025

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading and Inspection
- Loaded the Yellow Taxi dataset in Parquet format.
- Examined dataset dimensions, columns, data types, and unique values.
- Inspected the first and last records.

### 2. Data Cleaning
- Handled selected missing values.
- Checked duplicate records.
- Converted pickup and drop-off columns to datetime format.
- Identified suspicious passenger counts and trip distances.
- Removed suspicious zero-distance trips and invalid drop-off timestamps.
- Investigated unusually long trips and extreme values.

### 3. Feature Engineering
Created additional features:
- Trip duration (minutes)
- Pickup date
- Pickup hour
- Day of the week
- Weekend indicator
- Average speed
- Trip distance categories
- Trip duration categories

### 4. Exploratory Data Analysis (EDA)

Performed analysis on:
- Trip distance and duration
- Hourly and daily taxi demand
- Passenger count distribution
- Payment type distribution
- Vendor comparison
- Rate code analysis
- Pickup and drop-off locations
- Frequently travelled routes
- Store-and-forward status

### 5. Statistical Analysis
- Descriptive statistics using NumPy.
- Outlier detection using the Interquartile Range (IQR) method.
- Correlation analysis using Pandas.
- Distribution and relationship visualizations using Matplotlib and Seaborn.

## 📊 Key Insights

- The highest trip activity occurs between **6 PM and 7 PM**.
- Early morning hours show relatively low taxi demand.
- Friday is identified as the busiest day.
- Single-passenger trips are the most common.
- Credit card is the most frequently used payment method.
- Pickup Location ID **161** is the most frequent pickup location.
- Drop-off Location ID **236** is the most frequent drop-off location.
- Extreme trip distance and duration values indicate data quality anomalies.
- Trip distance and average speed show a positive correlation in the analysis.

## 📁 Repository Structure

```text
Yellow-Taxi-Analysis/
│
├── yellow_taxi.ipynb
├── yellow taxi project.pdf
└── README.md
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `yellow_taxi.ipynb` using Google Colab or Jupyter Notebook.
3. Download the January 2025 Yellow Taxi dataset in Parquet format from the NYC Taxi & Limousine Commission website.
4. Update the dataset path in the notebook if necessary.
5. Run the notebook cells to perform the analysis.

## Dataset

The dataset used for this Yellow Taxi Analysis project is available on Google Drive.

[Download Yellow Taxi Dataset](https://drive.google.com/file/d/1RYYbRHd2u2aNXD5FgJu8b7e9-kzxEy9M/view?usp=sharing)

Format: Parquet (.parquet)
File size: 56.4 MB

## 👩‍💻 Author

**Thanuja Sunku**

GitHub: [Thanujasunku](https://github.com/Thanujasunku)

---

⭐ If you find this project useful, feel free to explore the notebook and its analysis.
