# NYC Taxi KPIs - PySpark mini project

Processes about 3 million NYC yellow taxi trips (January 2024) with PySpark and computes KPIs.

- **read** - trips parquet and the taxi zone lookup csv
- **clean** - keep January trips, positive fares, 0.1 to 100 miles and 1 to 180 minutes (2,964,624 to 2,857,159 rows)
- **kpis** - total trips, revenue, average fare, distance, time and tip %, daily trips and revenue, busiest hours, trips by borough
- **save** - daily KPIs to `output/daily_kpis` as parquet

## Data

The data is not in the repo. Download it into `data/`:

```
mkdir -p data
curl -o data/yellow_tripdata_2024-01.parquet https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet
curl -o data/taxi_zone_lookup.csv https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv
```

Source: NYC Taxi & Limousine Commission trip record data.

## Run

Needs Java 17 or 21.

```
pip install -r requirements.txt
jupyter notebook taxi_kpis.ipynb
```

Then Kernel > Restart & Run All.
