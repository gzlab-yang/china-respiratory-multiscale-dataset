# Reproduction inputs

These are the program inputs used by the companion code repository:

| File | Rows/contents | Role |
| --- | --- | --- |
| `cases_snapshot.csv.gz` | 316,717 rows, 303 cities, 1,046 dates | curated case records; result of manual Excel cleaning |
| `model_snapshot.csv.gz` | 306 cities × 1,108 dates, 39 columns | migration, 27 weather variables, coordinates, region |
| `population_snapshot.csv` | 306 cities, 20 columns | 2020 population baseline and verification status |
| `city_registry.csv` | 303 rows | study-unit registry |
| `air_daily.csv.gz` | 332,088 rows, 16 columns | daily air-quality table used by `06`; raw hourly zips are not included |

Important: these are **not** DXY raw data. `cases_snapshot` was produced by manual
Excel cleaning from DXY records; there is no code for that step. The code
reproduces the 303 XLSX from these files (product-level), not the full chain.
See `../KNOWN_LIMITATIONS.md` and the code repository's `UPSTREAM.md`.
