# Spatio-Temporal PM₂.₅ Forecasting & Heatmap Generation

An end-to-end machine learning pipeline for next-day PM₂.₅ forecasting and spatial interpolation across 468 monitoring stations in Bihar (Jan–Nov 2024) and raw sensor networks in Kanpur. Built as part of **CS771: Introduction to Machine Learning** at IIT Kanpur.

## Key Highlights
- **Data Cleaning & Imputation:** Processed raw 15-minute UTC sensor readings from Kanpur (handling timezone conversion, anomalies, and missing values) into clean hourly time-series data (`kanpur_hourly_clean.csv`).
- **Next-Day Forecasting:** Engineered multi-group spatio-temporal features and trained regularized **Ridge Regression** models (`forecast.py`, `model.pkl`) to predict PM₂.₅ concentrations 24 hours ahead at 12:00 IST across all 468 Bihar stations.
- **Lead-Time & Spatial Analysis:** Evaluated multi-horizon predictive degradation and performed spatial interpolation over a 0.05° (~5 km) grid of 3,396 points to generate high-resolution PM₂.₅ heatmaps.

## Visual Results

### Spatial PM₂.₅ Heatmaps
![Spatial Comparison Maps](assets/part4_comparison_maps.png)

### Lead-Time Predictive Degradation
![Lead Time Analysis](assets/lead_time_analysis.png)

### Kanpur Diurnal PM₂.₅ Cycle
![Kanpur Daily Cycle](assets/kanpur_daily_cycle.png)

## Repository Structure
- `solution_notebook.py` — Full pipeline: EDA, Kanpur data cleaning, feature engineering, model training, lead-time analysis, and spatial mapping.
- `forecast.py` — Production inference function `forecast(history, issue_time)` returning 468 station predictions within the 10-second runtime budget.
- `model.pkl` — Trained Ridge Regression model artifact.
- `bihar_stations.csv` — Station coordinates (`sensor_id`, `latitude`, `longitude`).
- `kanpur_hourly_clean.csv` — Cleaned hourly Kanpur PM₂.₅ dataset.
- `report.pdf` — Detailed project report with methodology, error metrics, and analysis.
- `assets/` — Generated plots and spatial heatmaps.

## Usage
```bash
pip install numpy pandas scikit-learn matplotlib
```

To run inference with the trained model:
```python
import pandas as pd
from forecast import forecast

# history: wide DataFrame indexed by timestamp (IST) with 468 sensor_id columns
# issue_time: pd.Timestamp at 12:00 IST
preds = forecast(history, issue_time)
```
