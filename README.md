# 303-City Daily Dataset for Respiratory Infectious Disease Modeling (2020–2022)

Version 1.0.0 · 2026-12-10

[中文](README.zh-CN.md) | English

A curated daily dataset for 303 Chinese cities and other administrative units,
covering COVID-19 case counts, population mobility, meteorological conditions,
air quality, population baseline and province-level GDP, together with a
Guangdong province monthly table for three respiratory diseases.

## Overview

- **303 study units** across 31 provincial-level regions of mainland China
- **2020-01-03 to 2022-12-31**, 1,094 days per unit
- **53 columns**, one XLSX per unit (sheet `建模数据`)
- **Guangdong monthly table**: 2020-02 to 2026-10; tuberculosis and pertussis
  have 81 monthly values, influenza 41
- **Province-level GDP**: 2020–2022, 31 provinces × 3 years
- **Population**: 2020 census baseline, constant within unit

## Contents

```text
data/
  303_city_daily/            303 XLSX files, one per study unit
  guangdong_monthly/         呼吸道传染病数据（三种病）.xlsx
  province_gdp/              province_context.xlsx
  population/                306城市_2020七普人口_官方核验进度.xlsx
reproduction_inputs/         input files used by the companion code
audit/                       verification and anomaly records
checksums.sha256             SHA-256 checksums
```

## Data dictionary

See `DATA_DICTIONARY.md` for all 53 columns, units, definitions and missing-data
rules.

## Coverage

| Item | Coverage |
| --- | --- |
| Date index | 2020-01-03 to 2022-12-31, 1,094 days per unit |
| COVID-19 cumulative cases | 2020-02-03 to 2022-12-14 |
| COVID-19 daily new cases | 2020-02-04 to 2022-12-14 |
| Migration (in / out) | 2020-01-03 to 2022-12-31; 175 days missing per unit in 2020 |
| Weather (27 variables) | 2020-01-03 to 2022-12-31, complete |
| Air quality (6 pollutants) | 2020-01-03 to 2022-12-31; 2.11% overall missing, with uneven per-city coverage |
| Population | 2020 census baseline, constant within unit |
| GDP | province-year table, separate from the 53 city-day columns |

Empty cells are missing; zero is a valid observed value. See
`DATA_DICTIONARY.md` for column definitions and coverage.

## Usage

```python
import pandas as pd
from pathlib import Path

files = sorted(Path("data/303_city_daily").glob("*.xlsx"))
df = pd.concat([pd.read_excel(f, sheet_name="建模数据", dtype={"行政区划代码": str}) for f in files], ignore_index=True)
df["dataDate"] = pd.to_datetime(df["dataDate"])
print(df.shape)  # (331482, 53)
```

XLSX files may contain a few trailing blank rows; filter on `dataDate`.
The population column is a fixed 2020 baseline, not a daily time series.
Migration values are Baidu Qianxi relative indices, not person counts.
Check per-unit coverage before city-level analysis; see
`DATA_DICTIONARY.md`.

## Provenance

The dataset integrates records from DXY-COVID-19-Data (cases), China National
Environmental Monitoring Centre (hourly air quality), Baidu Qianxi (migration
index), AgERA5/CDS (weather), the 7th National Population Census, China
Statistical Yearbook, and Guangdong CDC public notices. Original providers and
terms are listed in `THIRD_PARTY.md`. Raw third-party files are not redistributed
here.

## Reproduction

Companion code repository:
https://github.com/gzlab-yang/china-respiratory-multiscale-code

```bash
git clone https://github.com/gzlab-yang/china-respiratory-multiscale-code.git
cd china-respiratory-multiscale-code
python -m pip install -r requirements.txt
python run_all.py
```

The code builds the 303 XLSX from the archived input snapshots in
`reproduction_inputs/`. `cases_snapshot.csv.gz` has 8 columns: the original 7
plus a three-region `所属地域` (东部/中部/西部; 100/103/100). The published 303
table's region column still comes from `model_snapshot.csv.gz`; the paper's
four-region view is derived from `所属省份`. Raw data acquisition and the
manual curation of the case series are outside the code repository; see the
code repository's `UPSTREAM.md` for the exact boundary.

## Citation

Citation metadata is in `CITATION.cff`. Please update the author list and the
paper reference before publication.

## License

License to be determined. See `LICENSE-TBD.md`. Code and data licenses should be
chosen separately; third-party source terms still apply.

## Contact

Please open a GitHub issue for questions or data corrections.
