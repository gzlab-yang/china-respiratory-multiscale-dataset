# Data folders

- `303_city_daily/`: 303 XLSX files, one per study unit, sheet `建模数据`.
  Each file has 1,094 date rows and 53 columns. The paper's Table S1 and figure
  counts refer to these units. See `../DATA_DICTIONARY.md`.
- `guangdong_monthly/呼吸道传染病数据（三种病）.xlsx`: 81 months (2020-02 to
  2026-10); TB/pertussis 81 values, influenza 41 values. Sheets: `发病数`,
  `说明`, `流感年度参考`.
- `province_gdp/province_context.xlsx`: 93 rows = 31 provinces × 2020/2021/2022;
  province-year GDP, unit 亿元. Not expanded to city-day rows.
- `population/306城市_2020七普人口_官方核验进度.xlsx`: 306-city population
  workbook with `人口核验状态` and `核验记录`. The 303-city subset has 193
  values marked “七普转引；未逐条核验原始公报” and one conflict (保定).
