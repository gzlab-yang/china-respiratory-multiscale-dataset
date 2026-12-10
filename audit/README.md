# Audit records

These files document the checks performed on the delivered 303-city product.
They are evidence, not model inputs.

| File | Contents |
| --- | --- |
| `verification_303.csv` | 303 rows, value-by-value comparison of the rebuilt table with the delivered XLSX; all “全部一致” |
| `疫情负新增记录.csv` | 60 negative daily-new-case records (minimum -107, 荆门 2020-02-20) |
| `累计下降核验.csv` | 60 cumulative-decline records |
| `新旧新增差异.csv` | 11 dates where the old and new daily-new series differ |
| `来源编码差异.csv` | 10 units with pre-2020 administrative codes |
| `整合核验汇总.csv` | per-city non-missing counts, negative counts, air missing days |
| `疫情同日重复合并.csv` | 2 same-day duplicate groups and the merge rule |
| `疫情无日期记录.csv` | 3 undated source rows |
| `城市文件校验值.csv` | per-file checksums of the delivered city files |
| `原整合摘要.json`, `原空气质量摘要.json`, `air_reproduction.json`, `upload_identity.json`, `export_smoke_test.json` | historical audit metadata from the 2026-11-01 build |

The audit records do not include a per-row `case_source` for the 169,571
carry-forward-like rows or a per-row source for the 2,210 positive-only and 51
cumulative differences. Those remain a known limitation.
