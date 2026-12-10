# 303 City Daily Dataset for Respiratory Infectious Disease Modeling (2020–2022)

Version: `v1.0.0` (2026-12-10)

[中文](README.zh-CN.md) | English

This repository contains the derived dataset described in the data paper:

- **303 city-level daily records**, 2020-01-03 to 2022-12-31, 53 columns, one XLSX per city;
- **Guangdong monthly notifiable disease table** (tuberculosis, pertussis, influenza);
- **province-level annual GDP** (2020–2022);
- **2020 census population baseline** for the 303 units, with the original verification status;
- the **reproduction inputs** and **audit records** used by the companion code repository.

The dataset is a *processed product*. The case series was curated manually in Excel
from DXY records before being archived as `cases_snapshot.csv.gz`; the companion
code starts from that snapshot. See `KNOWN_LIMITATIONS.md` and the code repository's
`UPSTREAM.md` for the exact reproducibility boundary.

## Files

```text
data/
  303_city_daily/            303 XLSX files, one per study unit
  guangdong_monthly/         呼吸道传染病数据（三种病）.xlsx
  province_gdp/              province_context.xlsx (93 rows = 31 provinces × 3 years)
  population/                306城市_2020七普人口_官方核验进度.xlsx
reproduction_inputs/
  cases_snapshot.csv.gz      curated case records used by the code
  model_snapshot.csv.gz      migration/weather/coordinates input used by the code
  population_snapshot.csv    population input used by the code
  city_registry.csv          303-unit registry
  air_daily.csv.gz           daily air-quality table used by the code (optional raw zips not included)
audit/
  verification_303.csv       value-by-value verification of the 303 delivered files
  疫情负新增记录.csv          negative daily-new-case records
  累计下降核验.csv            cumulative-decline records
  新旧新增差异.csv            old vs new daily-case differences
  来源编码差异.csv            admin-code differences
  整合核验汇总.csv            per-city counts and missingness
  ...                        other historical audit records
checksums.sha256             SHA-256 of the files in this repository
CHANGELOG.md                 version history
```

## Coverage

| Item | Coverage |
| --- | --- |
| Date index | 2020-01-03 to 2022-12-31, 1,094 days per unit |
| Case cumulative / new | 2020-02-03 (partial first day, 80/303 units) to 2022-12-14 |
| Migration (in/out) | 2020-01-03 to 2022-12-31; 175 days missing per unit in 2020 (2020-03-16 to 2020-09-21, four runs, longest 86 days) |
| Weather (27 variables) | 2020-01-03 to 2022-12-31, complete |
| Air quality (6 pollutants) | 2020-01-03 to 2022-12-31; 2.11% overall missing, but 济源/仙桃/琼海 have no air data at all |
| Population | 2020 census baseline, constant within unit |
| GDP | province-year table, not expanded to city-day rows |

Empty cells mean missing. Zero is a valid observed value. `新增病例` contains 60
negative values (retained anomalies; see `KNOWN_LIMITATIONS.md`). There is currently
no per-record quality-flag column; this is a known limitation.

## Reading the data

```python
import pandas as pd
from pathlib import Path

files = sorted(Path("data/303_city_daily").glob("*.xlsx"))
df = pd.concat([pd.read_excel(f, sheet_name="建模数据") for f in files], ignore_index=True)
df["dataDate"] = pd.to_datetime(df["dataDate"])
print(df.shape)  # (331482, 53)
```

The delivered XLSX files may contain a few trailing blank rows; drop rows where
`dataDate` is missing.

## Data dictionary and limitations

- `DATA_DICTIONARY.md`: 53 columns, units, coverage and missing policy.
- `KNOWN_LIMITATIONS.md`: case fill/negative values, DXY truncation, air coverage,
  population verification, metadata inconsistencies, migration gaps.
- `THIRD_PARTY.md`: original data providers and terms; raw third-party files are
  not redistributed here.

## Reproduction

The companion code repository reproduces the 303 XLSX from
`reproduction_inputs/` (product-level reproduction):

```bash
# clone both repositories side by side
git clone https://github.com/gzlab-yang/china-respiratory-multiscale-code.git
cd china-respiratory-multiscale-code
python -m pip install -r requirements.txt
python run_all.py
```

The code does **not** reproduce the manual Excel cleaning from DXY raw data,
the third-party DXY read step, the Baidu/CDS historical extraction, the
population/GDP/Guangdong curation, or the figures. See the code repository's
`UPSTREAM.md`.

## Provenance

Original providers include DXY-COVID-19-Data (cases), China National
Environmental Monitoring Centre (hourly air quality), Baidu Qianxi (migration
index), AgERA5/CDS (weather), the 7th National Population Census, China
Statistical Yearbook, and Guangdong CDC public notices. See `THIRD_PARTY.md`.
The case series was manually cleaned in Excel before being archived as a
snapshot; the exact manual edits are not fully machine-reproducible.

## Citation and license

Citation metadata is in `CITATION.cff`. **License is pending author confirmation**;
see `LICENSE-TBD.md`. Code license and data license should be chosen separately,
and third-party terms still apply.
