# Hotel Booking Cancellation Forecasting 📊

![R](https://img.shields.io/badge/R-4.0%2B-blue?logo=r)

Forecasting hotel booking cancellations using **time-series models** and **machine learning**.  
This repo contains the code and analysis from my Bachelor’s Thesis (2023/2024).


## 📌 Overview
Hotel booking cancellations can reach up to **60%** in some markets, creating major challenges for revenue management.  
This project compares different predictive models to forecast cancellation rates using the [Hotel Booking Demand dataset](https://www.kaggle.com/jessemostipak/hotel-booking-demand).

### Models Tested
- **ARIMA**
- **STL Decomposition (LOESS)**
- **Multiple Linear Regression (time-series)**
- **Random Forest (time-series)**


## ⚙️ Setup
**Requirements:**
- R (≥ 4.0)  
- Packages: `tidyverse`, `tsibble`, `forecast`, `randomForest`, `ggplot2`
