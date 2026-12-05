# NYC Yellow Taxi, October 2024 to September 2026

Final project of the Programming for Data Science course, DIA5, ESILV.

Team: Hechmi CHEMLI (team head), Ayoub LAMCHICHI - DIA5, Lina ZAAG, Jean VASSEUR.

## Dataset

Yellow Taxi Trip Records of the New York City Taxi and Limousine Commission (TLC), October 2024 to September 2026.
Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Each row is one taxi trip. It has a time (pickup and dropoff), a place (pickup and dropoff taxi zone) and a description (distance, fare, tip, payment).
The two years have about 93 million trips. The repository contains a random sample of 1 percent of the trips of each month (934,505 trips).

## Files

CHEMLI_notebook.ipynb: the notebook with all the functions, the four queries and the main function.

CHEMLI_slides.pdf and CHEMLI_slides.pptx: the slides of the presentation.

data/processed/yellow_tripdata_2024-10_2026-09_sample1.parquet: the 1 percent sample used in the notebook.

data/raw/taxi_zone_lookup.csv and data/raw/taxi_zones.zip: the list and the shapes of the taxi zones.

outputs/dashboard.html: a copy of the dashboard, as evidence that the dashboard works.

The official monthly files are not in the repository. The notebook downloads them only if the sample is missing.

## Queries

1. Grouping: revenue by pickup zone, and mean number of trips by day of the week and hour.
2. Frequent patterns: Apriori and association rules on the trip characteristics, including the tip.
3. Temporal: forecast of the number of trips per day with Prophet, compared with a simple rule (same day last week).
4. Spatial: KMeans clustering of the taxi zones, shown on a map.

## How to run

Install the libraries with pip install -r requirements.txt.
Open the notebook and run all the cells.
The last cell starts the Dash dashboard at http://127.0.0.1:8050/.
