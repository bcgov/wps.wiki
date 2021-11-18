# SQL Queries

## Dumping some raw weather data into csv format

```
\copy (select prediction_models.abbreviation, prediction_models.name as model_name, prediction_model_run_timestamps.prediction_run_timestamp as model_run_timestamp, weather_station_model_predictions.* from  weather_station_model_predictions  inner join prediction_model_run_timestamps on prediction_model_run_timestamps.id = weather_station_model_predictions.prediction_model_run_timestamp_id  inner join prediction_models on prediction_models.id = prediction_model_run_timestamps.prediction_model_id  where weather_station_model_predictions.prediction_timestamp >= '2021-07-25'  and weather_station_model_predictions.prediction_timestamp <= '2021-07-26') to 'query_for_jesse.csv' csv header;
```