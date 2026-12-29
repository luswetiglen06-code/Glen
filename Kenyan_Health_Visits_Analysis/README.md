# Kenya Health Visits Analysis

Analysis of 50,000 synthetic health visit records, by Glen Lusweti.

## What it does
Loads, cleans and explores the data, then predicts admission (classification) and visit cost (regression).

## Findings
- Patients with low oxygen were admitted more often (32% vs 12%).
- Admission is hard to predict: Random Forest F1 was 0.28.
- Linear Regression explained visit cost with an R2 of 0.71.

The data is synthetic, so the results do not describe real patients.

## Run it
    pip install -r requirements.txt
Then open `kenya_health_visits.ipynb` and run all cells.
