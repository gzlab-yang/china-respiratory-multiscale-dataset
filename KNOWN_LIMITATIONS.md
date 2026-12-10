# Known Limitations and Caveats

This file records issues that a user of the dataset must know. They are not
cosmetic: several of them change what can be claimed in a paper that uses the
data. Numbers below were computed from the delivered 303 XLSX files (and, where
stated, from the full `DXYArea.csv`).

## 1. The dataset is a processed product, not a raw DXY export

The case series is the result of:

```text
DXY raw data
  -> third-party DXY read code (not this repository)
  -> DXYArea.xlsx / DXYArea.csv
  -> manual Excel cleaning by the author (no code)
  -> cases_snapshot.csv.gz
  -> code 01-08
  -> 303 XLSX
```

The companion code repository starts at `cases_snapshot.csv.gz`. It reproduces
the 303 XLSX (product-level) but **cannot** reproduce the manual Excel cleaning
or the DXY read step (full-chain). See `UPSTREAM.md` in the code repository.

## 2. Case series: fill, negative values and coverage

- **169,571 city-days look like carry-forward.** For the 299 non-municipality
  units, 169,571 rows have cumulative cases equal to the previous day and daily
  new cases equal to 0; these dates have no corresponding DXY record. That is
  53.7% of the non-missing cumulative values (315,573).
- **2,210 dates have no DXY record but positive daily new cases**; 51 cumulative
  values differ from DXY, involving 18 units. These have no per-row source or
  flag.
- **No quality-flag column.** The 53 columns do not include `case_flag` or
  `case_source`, so a user cannot distinguish observed, carried-forward,
  supplemented, revised and unresolved values.
- **60 negative `新增病例` values** remain in the new-case field (minimum -107,
  荆门 2020-02-20; 上海 -91, 北京 -89, 咸宁 -66). Summing daily new cases can
  therefore produce negative counts. The audit files list the dates/values but
  not a per-row source.
- **`DXYArea.xlsx` is truncated at Excel's row limit.** It has 1,048,575 data
  rows, exactly the first 1,048,575 rows of the full `DXYArea.csv`
  (1,062,586 rows; all key fields match 100%). It loses 14,011 rows: 12,602
  before 2020-02-03 and 1,409 on 2020-02-03 (the CSV has 1,555 rows that day;
  the xlsx has 146). The case series starts 2020-02-03 with only 80/303 units;
  the full CSV starts 2020-01-22. 2020-01-03 to 2020-01-21 is absent upstream;
  2020-01-22 to 2020-02-03 is recoverable from the full CSV.
- **Case coverage is 2020-02-03 to 2022-12-14**, not the full 2020-01-03 to
  2022-12-31 index. Table 5 of the paper uses a window starting 2020-02-04 /
  2020-02-05; on the full 1,094-day index, cumulative missing is 15,909 (4.80%)
  and new-case missing is 16,476 (4.97%), not 0.36%/0.44%.

## 3. Air quality: three units have no data, plus an extreme outlier

- **济源、仙桃、琼海** have 0/6,564 cells for the six pollutants (100% missing);
  the original hourly files have no columns for these units.
- **儋州** 34.3% missing, **海东** 12.4%, **玉树** 7.4%, **陇南** 6.7%.
- Overall missing is 41,980 / 1,988,892 = 2.11%, which averages these gaps out.
- **石河子 2021-12-08**: raw 16:00 PM2.5 = 100,061 µg/m³, while other hours are
  96-219; the 24-hour mean is 4,333.5 µg/m³, but PM10 that day is 230.4. This is
  a raw spike that passes the ≥20-valid-hour rule. No outlier screen is applied.
- **4,406 days have PM2.5 > PM10** (26 days by more than 2×; maximum 18.8×,
  the 石河子 case). PM2.5 is a subset of PM10; these should be flagged or
  screened before analysis.

## 4. Migration: a six-month gap in 2020

- Every unit is missing **2020-03-16 to 2020-09-21** (175 days; four runs;
  longest 86 days, 2020-06-28 to 2020-09-21; only 15 days in that window have
  values). This is a Baidu `historycurve` window limitation, not random
  missingness.
- Overall missing is 106,050 / 662,964 = 16.00%. On the 364 days of 2020 in the
  index, the rate is 175/364 = 48.08% (the paper's 47.81% uses 175/366).
- 2021 and 2022 are complete.

## 5. Population baseline: values present, verification incomplete

- 303 values are present and plausible (e.g. 北京 21,893,095; 上海 24,870,895).
- Verification status in the 303 subset: 76 official originals, 29 provincial
  reprints, **193 “七普转引；未逐条核验原始公报”**, 2+2 pending review, and
  **1 conflict (保定)**. The status is in
  `data/population/306城市_2020七普人口_官方核验进度.xlsx`, not in the 53
  columns.
- 保定 uses 11,544,036 = 9,242,610 (保定) + 1,095,986 (定州) + 1,205,440
  (雄安新区); the source workbook flags a conflict with another published
  figure. The chosen scope should be documented.

## 6. Metadata / definition conflicts

- **Supplementary Table S1 is a 306-unit version** (山东 16 incl. 东营, 广东 21
  incl. 云浮, 新疆 6 incl. 和田地区), while the dataset has 303 units. The 303
  list excludes 东营、云浮、和田地区.
- **`所属地域` has three categories** (东部 100 / 中部 103 / 西部 100). The
  paper's four-region counts (东部 86 / 中部 83 / 西部 100 / 东北 34) require
  recoding 辽宁 14 and 吉林 8 + 黑龙江 12 into 东北. The delivered field does not
  contain a 东北 category.
- **Weather resolution**: the paper says 0.25°, but the code/AgERA5 grid is
  0.1° (1801 × 3600 points). The data values are AgERA5 0.1°.
- **10 units use pre-2020 administrative codes**: 毕节 522400→520500, 铜仁
  522200→520600, 海东 632100→630200, 山南 542200→540500, 日喀则 542300→540200,
  昌都 542100→540300, 林芝 542600→540400, 那曲 542400→540600, 吐鲁番
  652100→650400, 哈密 652200→650500.
- **`到武汉距离` is in the 53 columns but has no definition in the paper** (unit,
  calculation, why Wuhan). Add a definition or remove it.
- The paper's `空气质量 6 项` statement is not true for 济源、仙桃、琼海 (all
  missing); see §3.

## 7. GDP and Guangdong monthly table

- GDP is a **separate province-year table** (`province_context.xlsx`, 93 rows =
  31 provinces × 2020/2021/2022). It is not in the 53 columns and there is no
  code that expands it to city-day rows. If the paper says it was matched to
  city-day records, the column/code must be added.
- Guangdong monthly: 81 months (2020-02 to 2026-10); TB and pertussis 81 values,
  influenza 41 values (2023-06 to 2026-10). The 2020-02 to 2023-12 values match
  `呼吸道病毒传染病数据（部分）.xlsx`, but their `来源` is “用户原表”, not a
  public notice link. 2024-01 onward has notice links.

## 8. Verification and reproducibility boundary

- The code's `08` compares the rebuilt CSV with the delivered XLSX. That is a
  consistency check, not an independent check against the original sources.
- For a public repository, keep an `expected/manifest.json` (row/column/missing
  counts and canonical hashes) and compare the generated product to it, rather
  than only to the data repository's copy.
- Product-level reproduction: **PASS** (303/303). Full-chain reproduction:
  **not available** (manual Excel cleaning, third-party DXY read, Baidu/CDS
  extraction, population/GDP/Guangdong curation and figures are not in the
  code repository).

## 9. Practical guidance

- For city-level air analyses, exclude 济源、仙桃、琼海 or treat them as
  no-coverage; check 儋州/海东/玉树/陇南.
- For 2020 migration analyses, treat 2020-03-16 to 2020-09-21 as missing; do not
  interpolate without a explicit sensitivity analysis.
- For daily new-case analyses, decide explicitly how to treat the 60 negative
  values and the 169,571 carry-forward-like rows; a `case_flag` is recommended.
- For population-standardized rates, record the 2020 baseline and the 193/303
  unverified status; do not present the population as fully verified.
- For joins on `行政区划代码`, map the 10 old codes or use names.
