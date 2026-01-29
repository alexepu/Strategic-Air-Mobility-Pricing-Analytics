# Strategic Air Mobility & Pricing Analytics

## Overview
This project implements a comprehensive **end-to-end data science pipeline** for the aviation industry, analyzing domestic flight dynamics. It leverages a structured **Medallion Architecture** (Bronze/Silver/Gold) to transform raw flight booking data into actionable insights regarding pricing strategies, route connectivity, and passenger market segmentation.

## Core Analysis Modules
The project is structured into four main analytical stages, bridging the gap between raw data processing and advanced predictive modeling:

- **Data Engineering Pipeline:** Implementation of a robust ETL process that cleanses raw booking data, handles missing values, and engineers temporal features (e.g., duration calculation, seasonality extraction) and geospatial coordinates.
- **Exploratory Data Analysis (EDA):** In-depth statistical analysis of price distributions and seasonality trends.
  - **Price Volatility:** Analysis of pricing variance across airlines (e.g., identifying premium outliers vs. budget carriers).
  - **Temporal Trends:** Identification of peak travel seasons and optimal booking windows.
- **Geospatial Intelligence:** Utilization of **GeoPandas** to visualize network connectivity.
  - **Route Mapping:** Generating connectivity maps to identify major air corridors (e.g., Delhi-Mumbai).
  - **Traffic Density:** creating bubble maps to visualize airport congestion and traffic volume.
  - **Distance Calculation:** Computing geodesic distances to analyze the correlation between flight range and ticket price.
- **Machine Learning & Predictive Modeling:**
  - **Market Segmentation:** Application of **K-Means Clustering** to classify flights into distinct segments (e.g., "Budget Short-Haul" vs. "Premium Long-Haul").
  - **Price Drivers Analysis:** Using **Random Forest Regressor** to determine feature importance (Duration, Airline, Stops).
  - **Recommendation Engine:** A content-based recommender system using **K-Nearest Neighbors (KNN)** to suggest optimal flights based on user preferences.

## Tech Stack
- **Language:** Python
- **Data Engineering:** Pandas, NumPy
- **Geospatial Analysis:** GeoPandas, Shapely
- **Machine Learning:** Scikit-Learn (Random Forest, K-Means, KNN)
- **Visualization:** Seaborn, Matplotlib
- **Architecture:** Medallion (Bronze/Silver/Gold Layers)
