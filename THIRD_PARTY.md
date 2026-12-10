# Third-party sources and terms

This repository contains a **derived** dataset plus reproduction inputs. It does
not redistribute the full raw third-party files.

| Module | Original provider / channel | What is included here | What is not included |
| --- | --- | --- | --- |
| COVID-19 cases | DXY / DXY-COVID-19-Data (GitHub, archived); third-party crawler/export code | curated `cases_snapshot.csv.gz`; final case columns | full DXYArea.xlsx/CSV; manual Excel cleaning log |
| Air quality | China National Environmental Monitoring Centre, hourly city records | `air_daily.csv.gz`; final daily concentrations | the three raw hourly zip archives (large) |
| Migration | Baidu Qianxi `historycurve.jsonp` | migration columns in `model_snapshot.csv.gz` | raw API responses / crawler cache |
| Weather | AgERA5 / Copernicus CDS (DOI 10.24381/cds.6c68c9bb) | 27 weather columns in `model_snapshot.csv.gz` | raw NetCDF/GeoTIFF grids |
| Population | 7th National Population Census and provincial/city bulletins | 2020 baseline + verification status workbook | raw census PDFs |
| GDP | China Statistical Yearbook 2021–2023, Table 3-9 | `province_context.xlsx` | raw yearbook files |
| Guangdong monthly | Guangdong CDC public notices + an existing summary table | `呼吸道传染病数据（三种病）.xlsx` | raw notice PDFs/attachments |

Users must cite the original providers and comply with their terms. The DXY
repository is MIT-licensed; other providers have their own terms. The repository owner must
confirm what can be redistributed before publishing this repository publicly.
