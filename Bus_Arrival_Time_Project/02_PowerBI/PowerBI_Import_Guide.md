# Power BI handoff

## Import the prepared data

1. Open Power BI Desktop and choose **Home → Get data → Text/CSV**.
2. Select `Bus_Arrival_Cleaned_22249.csv` in this folder and choose **Transform Data**.
3. In Power Query, confirm these types before choosing **Close & Apply**:

| Columns | Type |
|---|---|
| `date` | Date |
| `departure_time`, `scheduled_arrival_time`, `actual_arrival_time` | Time |
| `trip_id`, `route`, `traffic_level`, `weather_condition`, `arrival_status` | Text |
| `distance_km`, `average_speed_kmh`, `delay_minutes` | Decimal number |
| `number_of_stops`, `passenger_count`, `departure_minutes`, `arrival_minutes`, `travel_time_min`, `departure_hour`, `day_of_week`, `month` | Whole number |

Dates use ISO format (`YYYY-MM-DD`); times use 24-hour `HH:MM`. `day_of_week` follows Python's numbering: Monday = 0 and Sunday = 6. Literal source labels such as `N/A` are preserved as categories; only blank/unparseable values in the required fields were removed. The CSV is already cleaned; avoid applying the notebook's row-removal steps again.

## Useful starter measures

Create these measures from **Modeling → New measure**:

```DAX
Trip Count = COUNTROWS('Bus_Arrival_Cleaned_22249')

Average Delay (min) =
AVERAGE('Bus_Arrival_Cleaned_22249'[delay_minutes])

Average Travel Time (min) =
AVERAGE('Bus_Arrival_Cleaned_22249'[travel_time_min])
```

For a first report page, use cards for trip count and average delay, a line chart for average delay by date, and bar charts for average delay by traffic level, weather, and route. Add slicers for date, route, traffic, and weather.

## Interpretation cautions

- `arrival_status` is retained from the cleaned source but the notebook found it conflicts with `delay_minutes`; do not use it as a dependable status KPI.
- The CSV contains historical observations, not live model predictions. Power BI will not run the notebook's XGBoost model by importing this file.
- `average_speed_kmh` is a trip-average measurement. The notebook notes it may not be available before a trip, so a deployed arrival forecast needs an appropriate pre-trip speed estimate.
- The saved model predicts `travel_time_min` (actual arrival minus departure), not `delay_minutes`. Keep those measures distinct.
