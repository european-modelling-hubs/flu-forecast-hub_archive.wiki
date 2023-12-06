Ground truth data about forecasting targets is contained in the [target-data folder](https://github.com/european-modelling-hubs/flu-forecast-hub/tree/main/target-data/ERVISS). In particular, the latest data file available can always be retrieved using the following [link](https://github.com/european-modelling-hubs/flu-forecast-hub/blob/main/target-data/ERVISS/latest-ILI_incidence.csv), while in the [snapshots folder](https://github.com/european-modelling-hubs/flu-forecast-hub/tree/main/target-data/ERVISS/snapshots) are contained historical data files. It is worth noting that the [latest file](https://github.com/european-modelling-hubs/flu-forecast-hub/blob/main/target-data/ERVISS/latest-ILI_incidence.csv) contains not only the new data points but also all available history. 

Each ground truth CSV file contains the following columns:

| column | column type | description |
| -------- | -------- | ------- |
| `location` | string | **ISO-2** code identifying the country|
| `truth_date` | date | Date in format **YYYY-MM-DD**: the last day of the truth week (Sunday)|
| `year_week` | string | String indicating the year and week to which truth data relates |
| `value ` | decimal | ILI incidence per $100,000$|