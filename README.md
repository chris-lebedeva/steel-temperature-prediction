# Industrial Steel Temperature Prediction

This project focuses on predicting the final steel temperature during ladle treatment to help reduce energy consumption and stabilize production quality.

## Goal

Build a machine learning model to:

- predict the final measured temperature of a steel batch;
- identify key technological factors affecting the temperature.

## Data

The project uses production data on:

- electrode heating;
- bulk and wire material additions;
- gas purging;
- temperature measurements.

Each steel batch is identified by `key`.

## Workflow

The project included:

- data overview and preprocessing;
- exploratory data analysis;
- feature engineering;
- creation of a unified dataset with one row per batch;
- model training and hyperparameter tuning;
- feature importance analysis;
- business recommendations.

## Models and Results

The following models were compared:

- `RandomForestRegressor`
- `HistGradientBoostingRegressor`
- `MLPRegressor`

Best model:

**HistGradientBoostingRegressor**

Test result:

**MAE = 6.22**

## Key Insights

The most important factors were:

- initial temperature;
- total heating duration;
- share of active heating time.

## Recommendations

The model can be used to support operators by:

- predicting overheating or underheating before the final measurement;
- suggesting when to adjust heating;
- helping reduce unnecessary energy consumption;
- improving control over the target temperature range.

## Conclusion

The project shows how machine learning can help forecast steel temperature and support more stable and energy-efficient production.

---

Created by [Christina Lebedeva](https://github.com/chris-lebedeva)
