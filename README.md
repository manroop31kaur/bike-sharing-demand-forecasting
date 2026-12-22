# bike-sharing-demand-forecasting
Forecasting next-day bike-share demand in Python: data cleaning, feature engineering and a comparison of exponential smoothing and machine learning models on the UCI Bike Sharing dataset.
# Forecasting Next-Day Bike-Sharing Demand

Forecasts daily Capital Bikeshare rentals to support rebalancing and staffing plans.
Group project for BIA 5402 Machine Learning 2, Humber College.

## Data
[UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
(Fanaee-T & Gama), 731 days, 2011–2012.

## Approach
- Removed leakage columns and repaired an invalid humidity value
- Capped outliers using a past-only window
- Built 39 calendar, weather, lag and rolling features
- Used a chronological split and time-series cross-validation

## Results (test: Sep 21 – Dec 31, 2012)
| Model | MAE | RMSE |
|---|---|---|
| Gradient Boosting (tuned) | 723 | 1,027 |
| Linear Regression | 765 | 1,088 |
| Random Forest | 899 | 1,274 |
| Holt-Winters | 912 | 1,378 |
| Seasonal naive (baseline) | 1,284 | 1,826 |

Tuned Gradient Boosting reduced MAE by 43.7% against the baseline.

## Limitations
The machine learning models use observed weather for the forecast day, so accuracy
with real weather forecasts would likely be lower. The test period covers only
autumn and early winter.

## Tools
Python, pandas, scikit-learn, statsmodels

## Files
- `rawdata.ipynb`: data cleaning and features
- `BikeSharing.ipynb`: modelling and evaluation

## My role
Data preparation: profiling, missing value, outlier and timestamp checks,
lag, rolling and time features, and the cleaned data export.
