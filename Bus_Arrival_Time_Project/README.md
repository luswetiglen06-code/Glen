# Bus Arrival Time Project

Public-safe project subset for the Nairobi CBD bus arrival analysis. This folder contains the modeling notebook, original trip dataset, and Power BI-ready cleaned data and import guide.

## Power BI

Open Power BI Desktop and choose **Home ? Get data ? Text/CSV**, then select `02_PowerBI/Bus_Arrival_Cleaned_22249.csv`. Follow `02_PowerBI/PowerBI_Import_Guide.md` to check field types and build starter measures.

## Data and model

The cleaned dataset contains 22,249 trips and 20 columns. The saved notebook's test results report XGBoost MAE 7.66 minutes, RMSE 9.65 minutes, and R? 0.961. The timetable baseline comparison in the original report is not reproduced in the saved notebook and needs verification.

The report, presentation, and supervision form are intentionally excluded from this public upload because they include personal or identifying information.
