# Reproduction inputs

These are the program inputs used by the companion code repository:

| File | Rows/contents | Role |
| --- | --- | --- |
| `cases_snapshot.csv.gz` | 316,717 rows, 303 cities, 1,046 dates, 8 columns | curated case records; result of manual Excel cleaning; 8th column `所属地域` is a three-region field |
| `model_snapshot.csv.gz` | 306 cities × 1,108 dates, 39 columns | migration, 27 weather variables, coordinates, region |
| `population_snapshot.csv` | 306 cities, 20 columns | 2020 population baseline and verification status |
| `city_registry.csv` | 303 rows | study-unit registry |
| `air_daily.csv.gz` | 332,088 rows, 16 columns | daily air-quality table used by `06`; raw hourly zips are not included |

Important: these are **not** DXY raw data. `cases_snapshot` was produced by manual
Excel cleaning from DXY records; there is no code for that step. The code
reproduces the 303 XLSX from these files (product-level), not the full chain.

`cases_snapshot.csv.gz` has 8 columns. The first 7 are unchanged from the
2026-12-10 snapshot; the 8th, `所属地域`, is the source three-region
classification (东部/中部/西部; 100/103/100 units). It does not add a
four-region field. The published 303 table's `所属地域` column still comes from
`model_snapshot.csv.gz`; the paper's four-region view is derived from
`所属省份`.

See `../DATA_DICTIONARY.md` and the code repository's `UPSTREAM.md`.
