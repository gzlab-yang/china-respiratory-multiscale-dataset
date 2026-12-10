# Data Dictionary

One row per study unit per natural day. `dataDate` is the key; the 53 columns are listed below in file order. Empty cells are missing; zero is an observed value. See `KNOWN_LIMITATIONS.md` for known issues.

| # | Column | Unit / type | Definition | Coverage / note |
| --- | --- | --- | --- | --- |
| 0 | `dataDate` | date | 自然日索引；2020-01-03 至 2022-12-31 | 每城 1,094 天 |
| 1 | `城市` | text | 研究单元名称 | 303 个单元 |
| 2 | `行政区划代码` | text | 源表保留的行政区划代码（10 个城市为旧代码，见 KNOWN_LIMITATIONS） | 6 位文本 |
| 3 | `所属省份` | text | 省级行政区 | 31 个省级行政区 |
| 4 | `所属地域` | text | 数据源的三类地域：东部/中部/西部（论文的四类统计需重编码，见 KNOWN_LIMITATIONS） | 3 类 |
| 5 | `迁徙指数-迁入` | index | 百度迁徙迁入规模指数；不是人数 | 2020-03-16—09-21 缺失 |
| 6 | `迁徙指数-迁出` | index | 百度迁徙迁出规模指数；不是人数 | 同上 |
| 7 | `每日累计确诊` | cases | 当日累计报告确诊病例；缺失=未报告/未核实 | 2020-02-03—2022-12-14 |
| 8 | `新增病例` | cases | 相邻两日累计确诊之差；可为负（历史修订），见 KNOWN_LIMITATIONS | 2020-02-05—2022-12-14 |
| 9 | `纬度` | degree | 城市定位点纬度 | 固定 |
| 10 | `经度` | degree | 城市定位点经度 | 固定 |
| 11 | `10米高度风速-24小时平均值` | m/s | 10 m wind speed, 24 h mean |  |
| 12 | `2 米高度的相对湿度（06 小时数据）` | % | 2 m relative humidity at 06 local time |  |
| 13 | `2 米高度的相对湿度（09 小时数据）` | % | 2 m relative humidity at 09 local time |  |
| 14 | `2 米高度的相对湿度（12 小时数据）` | % | 2 m relative humidity at 12 local time |  |
| 15 | `2 米高度的相对湿度（15 小时数据）` | % | 2 m relative humidity at 15 local time |  |
| 16 | `2 米高度的相对湿度（18 小时数据）` | % | 2 m relative humidity at 18 local time |  |
| 17 | `2米气温-日最高值` | K | 2 m temperature, daily maximum |  |
| 18 | `2米气温-白天最高值` | K | 2 m temperature, daytime maximum |  |
| 19 | `2米气温-日平均值` | K | 2 m temperature, daily mean |  |
| 20 | `2米气温-白天平均值` | K | 2 m temperature, daytime mean |  |
| 21 | `2米气温-夜间平均值` | K | 2 m temperature, nighttime mean |  |
| 22 | `2米气温-日最低值` | K | 2 m temperature, daily minimum |  |
| 23 | `2米气温-夜间最低值` | K | 2 m temperature, nighttime minimum |  |
| 24 | `液态降水时长占比` | 1 | liquid precipitation duration fraction |  |
| 25 | `降水通量` | mm/d | precipitation flux, daily total |  |
| 26 | `24小时平均雪深` | cm | snow depth, 24 h mean |  |
| 27 | `太阳辐射通量` | J/(m²·d) | solar radiation flux, daily total |  |
| 28 | `24小时平均水汽压` | hPa | vapour pressure, 24 h mean |  |
| 29 | `2米高度24小时平均露点温度` | K | 2 m dew point, 24 h mean |  |
| 30 | `2米高度日最大相对湿度（推导值）` | % | 2 m relative humidity, daily maximum (derived) |  |
| 31 | `2米高度日最小相对湿度（推导值）` | % | 2 m relative humidity, daily minimum (derived) |  |
| 32 | `24小时平均云量` | 1 | cloud cover, 24 h mean |  |
| 33 | `降水时长占比` | 1 | precipitation duration fraction |  |
| 34 | `参考作物蒸散量（Penman-Monteith，FAO56公式）` | mm/d | reference evapotranspiration, FAO56 |  |
| 35 | `24小时平均积雪水当量` | cm | snow water equivalent, 24 h mean |  |
| 36 | `固态降水时长占比` | 1 | solid precipitation duration fraction |  |
| 37 | `日最高温度对应的水汽压差` | hPa | vapour pressure deficit at daily maximum temperature |  |
| 38 | `到武汉距离` | km | 源建模表保留的到武汉距离；论文未给出定义 | 建议在数据字典中补充或删除 |
| 39 | `城市人口` | persons | 2020 年七普常住人口固定基线；不是逐日人口 | 固定 |
| 40 | `pm25_daily_mean_ug_m3` | µg/m³ | PM2.5 日均浓度；≥20 有效小时 | 缺失=有效小时不足 |
| 41 | `pm10_daily_mean_ug_m3` | µg/m³ | PM10 日均浓度；≥20 有效小时 | 同上 |
| 42 | `so2_daily_mean_ug_m3` | µg/m³ | SO2 日均浓度；≥20 有效小时 | 同上 |
| 43 | `no2_daily_mean_ug_m3` | µg/m³ | NO2 日均浓度；≥20 有效小时 | 同上 |
| 44 | `co_daily_mean_mg_m3` | mg/m³ | CO 日均浓度；≥20 有效小时 | 同上 |
| 45 | `o3_daily_max_8h_ug_m3` | µg/m³ | O3 日最大 8 小时平均；17 个候选窗口，每窗≥6 有效小时，≥14 个有效窗口 | 缺失=有效窗口不足 |
| 46 | `pm25_valid_hours` | hours | PM2.5 当日有效小时数（0–24） |  |
| 47 | `pm10_valid_hours` | hours | PM10 当日有效小时数（0–24） |  |
| 48 | `so2_valid_hours` | hours | SO2 当日有效小时数（0–24） |  |
| 49 | `no2_valid_hours` | hours | NO2 当日有效小时数（0–24） |  |
| 50 | `co_valid_hours` | hours | CO 当日有效小时数（0–24） |  |
| 51 | `o3_valid_hours` | hours | O3 当日有效小时数（0–24） |  |
| 52 | `o3_valid_8h_windows` | count | O3 当日有效 8 小时窗口数（0–17） |  |

## Coverage and missing policy

- Date index: 2020-01-03 to 2022-12-31, 1,094 days per unit.
- Cases: 2020-02-03 (partial first day, 80/303 units) to 2022-12-14. The first 31 days of 2020 and the last 17 days of 2022 have no case records.
- Migration: 175 days missing per unit in 2020, 2020-03-16 to 2020-09-21 (four runs, longest 86 days); 2021–2022 complete.
- Weather: 27 variables, complete for 2020-01-03 to 2022-12-31.
- Air: 6 pollutants; 2.11% overall missing, but 济源/仙桃/琼海 have no air data at all; 儋州 34.3%, 海东 12.4%, 玉树 7.4%, 陇南 6.7% missing.
- Population: 2020 census baseline, constant within unit; 193/303 values are “七普转引；未逐条核验原始公报”, one conflict (保定).
- GDP: separate province-year table (`data/province_gdp/province_context.xlsx`), not in the 53 columns.
- No per-record quality-flag column is included; this is a known limitation.
