# NYC Yellow Taxi, September 2026

Final project of the Programming for Data Science course, DIA5, ESILV.

Team: Hechmi CHEMLI (team head), Ayoub LAMCHICHI - DIA5, Lina ZAAG, Jean VASSEUR.

## Dataset

Yellow Taxi Trip Records of the New York City Taxi and Limousine Commission (TLC), September 2026.
Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Each row is one taxi trip. It has a time (pickup and dropoff), a place (pickup and dropoff taxi zone) and a description (distance, fare, tip, payment).
The full month has about 3.9 million trips. The repository contains a random sample of 10 percent of the trips.

## Files

CHEMLI_notebook.ipynb: the notebook with all the functions, the four queries and the main function.

data/processed/yellow_tripdata_2026-09_sample10.parquet: the 10 percent sample used in the notebook.

data/raw/taxi_zone_lookup.csv and data/raw/taxi_zones.zip: the list and the shapes of the taxi zones.

outputs/dashboard.html: a copy of the dashboard figures, as evidence that the dashboard works.

The full monthly file is not in the repository. The notebook downloads it only if the sample is missing.

## Queries

1. Grouping: revenue by pickup zone.
2. Frequent patterns: Apriori and association rules on the trip characteristics.
3. Temporal: forecast of the number of trips per hour with Prophet.
4. Spatial: KMeans clustering of the pickup places.

## How to run

Install the libraries with pip install -r requirements.txt.
Open the notebook and run all the cells.
The last cell starts the Dash dashboard at http://127.0.0.1:8050/.
