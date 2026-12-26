# SpaceX Falcon 9 First-Stage Landing Prediction

**IBM Data Science Professional Certificate — Applied Data Science Capstone**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![Plotly Dash](https://img.shields.io/badge/Plotly-Dash-teal.svg)](https://dash.plotly.com/)

---

## Project Overview

SpaceX advertises Falcon 9 rocket launches at approximately **$62 million**, whereas other commercial launch providers charge upwards of **$165 million**. Much of this cost advantage comes from SpaceX's ability to recover and reuse the first-stage booster.

The goal of this capstone project is to predict whether the Falcon 9 first stage will land successfully using historical launch data, enabling an accurate estimation of launch costs for competitive bidding.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `SpaceX_Falcon9_Capstone_Presentation.pdf` | Complete 13-slide final presentation summarizing methodology, visual/SQL/geospatial results, Dash analytics, and classification models. |
| `01_SpaceX_Data_Collection_and_Wrangling.ipynb` | Collects launch data via the SpaceX v4 REST API and Wikipedia web scraping (`BeautifulSoup`), cleans missing values, and creates binary landing labels (`Class`). |
| `02_SpaceX_EDA_SQL_and_Visualization.ipynb` | Performs exploratory data analysis using SQLite SQL queries and Matplotlib/Seaborn visualizations, followed by one-hot feature engineering. |
| `03_spacex_dash_app.py` | Interactive Plotly Dash web application with site dropdowns, payload mass range sliders, pie charts, and scatter plots. |
| `04_SpaceX_Machine_Learning_Prediction.ipynb` | Builds, tunes (`GridSearchCV` with 10-fold CV), and evaluates Logistic Regression, SVM, Decision Tree, and KNN classifiers. |

---

## End-to-End Methodology

1. **Data Collection & Wrangling:**
   - Queried the SpaceX REST API (`/v4/launches/past`) and scraped historical Falcon 9 tables from Wikipedia.
   - Filtered to **90 single-core Falcon 9 launches**, imputed missing `PayloadMass` with the column mean (`6,104.96 kg`), and engineered **83 numeric features** via one-hot encoding.
2. **Exploratory Data Analysis (Visual & SQL):**
   - Analyzed relationships across `FlightNumber`, `PayloadMass`, `Orbit`, and `LaunchSite` using Seaborn and 10 structured SQL queries.
3. **Interactive Analytics (Folium & Plotly Dash):**
   - Mapped launch pads and proximity distances (coastlines, railways, highways, and cities) using `Folium`.
   - Built an interactive `Plotly Dash` application for real-time site and payload filtering.
4. **Predictive Modeling (Classification):**
   - Standardized features (`StandardScaler`), applied an 80/20 train-test split (`72` train / `18` test), and tuned 4 classification algorithms via 10-fold `GridSearchCV`.

---

## Key Results Summary

- **Launch Site Performance:** `KSC LC-39A` and `VAFB SLC-4E` achieved the highest recovery rate at **76.9%**.
- **Orbital Trajectory Impact:** `ES-L1`, `GEO`, `HEO`, and `SSO` missions achieved **100% landing success**, while high-energy `GTO` missions saw **51.9%** recovery.
- **Temporal Trend:** Landing success climbed from **0% (2010–2013)** to **90.0% in 2019** as Block 5 hardware matured.
- **Model Accuracy:** All four tuned classifiers achieved **83.33% out-of-sample test accuracy** (`15/18` correct, with **100% recall** on successful landings), and Decision Tree reached **88.89% cross-validation accuracy**.

---

## How to Run the Interactive Dash App

```bash
# 1. Install required packages
pip install pandas dash plotly

# 2. Run the Dash application
python 03_spacex_dash_app.py
```

Open your browser and navigate to `http://127.0.0.1:8050/` to explore the dashboard.

---

## Author

**Vladimir Bunic**  
GitHub: [https://github.com/vladimirbunic/spacex-falcon9-capstone](https://github.com/vladimirbunic/spacex-falcon9-capstone)
