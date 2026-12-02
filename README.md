# Bike-Sharing Demand Analysis & Forecasting
Predicting hourly bike rentals from time and weather data.

## Data
Bike Sharing Dataset, UCI Machine Learning Repository (ID 275),
Capital Bikeshare, Washington D.C., 2011-2012. DOI: 10.24432/C5W894
Fanaee-T, H. (2013). Bike Sharing [Dataset]. https://doi.org/10.24432/C5W894

## How to run
```
pip install -r requirements.txt
jupyter notebook notebooks/bike_analysis.ipynb   # creates bikes_clean.csv and bike_model.joblib
streamlit run app.py                             # needs both files next to app.py
```

## Results
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Baseline (averages) | | | |
| Linear regression | | | |
| Random forest | | | |

*(paste the table printed by the notebook)*

## Key findings
- ...

## Limitations
- Data is from 2011-2012 and one city; results may not transfer
- Some hours are missing from the data
- No station-level data; findings show association, not causation
- Dashboard predictor fixes wind speed, feels-like temperature and year
