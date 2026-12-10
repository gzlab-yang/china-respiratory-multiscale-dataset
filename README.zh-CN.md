# 中国 303 城日尺度呼吸道传染病建模数据集（2020—2022）

版本 1.0.0 · 2026-12-10

[English](README.md) | **中文**

面向中国 303 个城市及其他行政单元构建的日尺度数据集，涵盖新冠病例、
人口迁徙、气象条件、空气质量、人口基线和省级 GDP，并附广东省三种呼吸道
传染病的月度报告发病数表。

## 概况

- **303 个研究单元**，覆盖中国大陆 31 个省级行政区
- **2020-01-03 至 2022-12-31**，每城 1,094 天
- **53 列**，一个研究单元一个 XLSX（工作表 `建模数据`）
- **广东省月表**：2020-02 至 2026-10；肺结核、百日咳各 81 个月，流感 41 个月
- **省级 GDP**：2020—2022，31 省 × 3 年
- **人口**：2020 年七普固定基线

## 目录

```text
data/
  303_city_daily/            303 个 XLSX，一个研究单元一个文件
  guangdong_monthly/         呼吸道传染病数据（三种病）.xlsx
  province_gdp/              province_context.xlsx
  population/                306城市_2020七普人口_官方核验进度.xlsx
reproduction_inputs/         配套代码使用的输入文件
audit/                       核验与异常记录
checksums.sha256             文件校验值
```

## 数据字典

53 列的字段名、单位、定义和缺失规则见 `DATA_DICTIONARY.md`。

## 覆盖

| 项目 | 覆盖 |
| --- | --- |
| 日期索引 | 2020-01-03 至 2022-12-31，每城 1,094 天 |
| 新冠累计病例 | 2020-02-03 至 2022-12-14 |
| 新冠每日新增 | 2020-02-04 至 2022-12-14 |
| 迁徙（迁入 / 迁出） | 2020-01-03 至 2022-12-31；2020 年每城缺 175 天 |
| 气象（27 项） | 2020-01-03 至 2022-12-31，完整 |
| 空气质量（6 项） | 2020-01-03 至 2022-12-31；总体缺失 2.11%，分城市覆盖不均 |
| 人口 | 2020 年七普固定基线 |
| GDP | 省级年表，独立于 53 列城市日表 |

空单元格表示缺失，0 表示有效观测。字段定义与覆盖见 `DATA_DICTIONARY.md`。

## 使用

```python
import pandas as pd
from pathlib import Path

files = sorted(Path("data/303_city_daily").glob("*.xlsx"))
df = pd.concat([pd.read_excel(f, sheet_name="建模数据", dtype={"行政区划代码": str}) for f in files], ignore_index=True)
df["dataDate"] = pd.to_datetime(df["dataDate"])
print(df.shape)  # (331482, 53)
```

XLSX 末尾可能有少量空行，按 `dataDate` 是否为空过滤即可。人口列是 2020 年
固定基线，不是逐日人口；迁徙是百度迁徙相对指数，不是人数。城市级分析前
请检查各研究单元的实际覆盖，字段定义见 `DATA_DICTIONARY.md`。

## 来源

数据整合自 DXY-COVID-19-Data（病例）、中国环境监测总站（小时空气质量）、
百度迁徙（迁徙指数）、AgERA5/CDS（气象）、第七次全国人口普查、中国统计年鉴、
广东省疾控中心公开通报。原始提供方与使用条款见 `THIRD_PARTY.md`。本仓库不
重分发第三方原始文件。

## 复现

配套代码仓库：
https://github.com/gzlab-yang/china-respiratory-multiscale-code

```bash
git clone https://github.com/gzlab-yang/china-respiratory-multiscale-code.git
cd china-respiratory-multiscale-code
python -m pip install -r requirements.txt
python run_all.py
```

代码从 `reproduction_inputs/` 中的输入快照生成 303 个 XLSX。原始数据获取和
病例序列的人工整理不在代码仓库内，具体边界见代码仓库的 `UPSTREAM.md`。

## 引用

引用元数据见 `CITATION.cff`。正式发布前请补充作者列表和论文引用信息。

## 许可

许可证待确定，见 `LICENSE-TBD.md`。代码与数据应分别选择许可证；第三方
原始数据的条款仍然适用。

## 联系

问题或数据更正请提交 GitHub Issue。
