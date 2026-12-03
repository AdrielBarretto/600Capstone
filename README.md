# Weather Temperature Forecasting
600Capstone

This is the STAT 600 Capstone project for Yimin, Adriel, and Ziyi

This project predicts **daily maximum, mean, and minimum temperatures on days 16–20** of each available month at 15 target airports. It uses weather observations from **days 1–15** at all 98 airports and a previously fitted Ridge model. No retraining is required to make predictions.

## Files

- `process_weather.ipynb` — converts raw `.rda` (or supported CSV) weather data into engineered daily features.
- `predict_ridge_all98_auto_dates.ipynb` — loads the saved Ridge model and creates forecasts.
- `model/ridge_slopes.csv` — fitted Ridge coefficients for 225 prediction tasks.
- `model/ridge_feature_stats.csv` — training-time imputation and standardization statistics.
- `model/ridge_climatology.csv` — historical climatology used to calculate anomalies.
- `outputs/` — processed weather data and prediction CSVs.

## Run in Google Colab

1. Put the notebooks, new raw weather file, and `model/` folder in Google Drive. The notebooks currently use:

   ```text
   MyDrive/STATS600/git hub ready/
   ```

2. Open **`process_weather.ipynb`**. Change `INPUT_FILE` to the new `.rda` path and run all cells. Set `SAVE_PROCESSED_CSV = True`. This creates:

   ```text
   outputs/processed_weather.csv
   ```

   **Dates must be correct.** If the raw file has no dates, supply `INPUT_START_DATE` for consecutive days or `INPUT_DATES_CSV` for explicit dates. Do not guess the year from the filename.

3. Open **`predict_ridge_all98_auto_dates.ipynb`** and run all cells. By default, `PREDICTION_YEARS = None` automatically finds eligible months in the processed data. The notebook loads the three CSVs from `model/` and saves:

   ```text
   outputs/predictions_<year>.csv
   outputs/predictions_all_years.csv   # if multiple years are predicted
   ```

## Input and output requirements

- A month can be predicted when **all 98 airports have a row for each date from day 1 through day 15**. Missing individual weather measurements are handled using the saved model's imputation values.
- Incomplete months are reported and skipped by default.
- Each eligible month gives **225 predictions**: 15 target airports × 3 temperature outcomes × 5 forecast days. A complete year gives **2,700 predictions**.
- The output includes `airport`, `forecast_variable`, `forecast_day`, `year`, `month`, `forecast_date`, and `predicted_temp_f`.

## Important check

**Inspect the predictions before using them.** A previous processed-data run produced astronomically large temperatures, indicating a possible input/preprocessing mismatch. Confirm that dates are correct, forecasts are within plausible temperature ranges, and maximum/mean/minimum temperatures are reasonably ordered. The notebooks have not been established as reliable for every new raw `.rda` file.
