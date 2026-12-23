# Public repository scope and consistency notes

This upload is the approved public-safe subset. It includes the modeling notebook, source trip workbook, cleaned Power BI CSV, import guide, and this audit. It intentionally excludes the project report, presentation, and supervision form, which contain identifying information.

The cleaned CSV contains 22,249 rows and 20 columns, consistent with the saved notebook's documented cleaning stages. Key saved notebook results: Random Forest MAE 8.496 min, RMSE 10.670 min, R? 0.9529; XGBoost MAE 7.664 min, RMSE 9.650 min, R? 0.9615; XGBoost test trips within 10 minutes: 70.8%.

The saved notebook does not reproduce the timetable/average-guess baseline comparison described in the excluded report; verify it independently before relying on those baseline figures. `arrival_status` was found inconsistent with recorded delay and should not be treated as a reliable KPI.
