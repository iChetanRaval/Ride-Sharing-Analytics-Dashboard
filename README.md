# Ride-Sharing Analytics Dashboard | Ola Dataset Analysis

<div align="center">

![Power BI](https://img.shields.io/badge/Power-BI-yellow?style=for-the-badge&logo=powerbi)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-blue?style=for-the-badge)

*A comprehensive data analytics project analyzing 100,000+ ride records to optimize ride-sharing operations*

</div>

## 📊 Project Overview

This project presents a complete **data analytics solution** for Ola ride-sharing platform, analyzing **100,000+ ride records** to uncover booking patterns, cancellation reasons, and revenue optimization opportunities. The project demonstrates end-to-end data analysis capabilities from data extraction to interactive dashboard creation.

## 🎯 Business Objectives

- **📈 Identify Booking Trends**: Analyze ride patterns across time, locations, and user segments
- **🚫 Reduce Cancellations**: Understand and mitigate cancellation reasons to minimize revenue loss
- **💰 Optimize Revenue**: Analyze fare distribution and payment method performance
- **👥 Improve Resource Allocation**: Optimize driver distribution based on demand patterns
- **📊 Business Intelligence**: Create interactive dashboards for real-time decision making

## 🛠️ Tech Stack

| Component | Technology Used |
|-----------|----------------|
| **Data Analysis** | Python, Pandas, NumPy |
| **Data Visualization** | Power BI, Matplotlib, Seaborn |
| **Database & Querying** | SQL (PostgreSQL) |
| **Data Processing** | ETL Pipelines, Data Cleaning |
| **Statistical Analysis** | Exploratory Data Analysis (EDA) |

## 📁 Dataset Overview

The dataset contains **100,000+ ride records** with comprehensive details:

### Ride Information
- `ride_id`, `booking_datetime`, `ride_date`, `pickup_time`, `completion_time`
- `pickup_location`, `drop_location`, `ride_distance_km`, `fare_amount`
- `ride_duration`, `wait_time`, `surge_multiplier`

### User & Driver Details
- `user_id`, `driver_id`, `user_rating`, `driver_rating`
- `user_segment`, `driver_experience_months`

### Payment & Cancellation
- `payment_method` (Cash, UPI, Credit Card, Wallet)
- `payment_status`, `cancellation_reason`
- `cancelled_by` (User/Driver), `cancellation_time`

### Operational Metrics
- `ride_status` (Completed, Cancelled, No-show)
- `peak_hour_indicator`, `weekday_weekend`
- `city_zone`, `vehicle_type
