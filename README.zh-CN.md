# 中国 303 城日尺度呼吸道传染病建模数据集（2020—2022）

版本：`v1.0.0`（2026-12-10）

[English](README.md) | **中文**

本仓库是论文配套的**派生数据产品 + 复现输入 + 审计记录**，不是 DXY 原始数据仓库。
病例序列是作者用 Excel 手工清洗后归档的 `cases_snapshot`，配套代码从该快照开始；
完整说明见 `KNOWN_LIMITATIONS.md` 和代码仓库的 `UPSTREAM.md`。

## 包含什么

- **303 个城市日文件**：2020-01-03 至 2022-12-31，每城 1,094 天，53 列；
- **广东省三病月表**：肺结核、百日咳、流行性感冒；
- **省级年度 GDP**：2020—2022，31 省 × 3 年；
- **2020 年七普人口基线**：303 个研究单元，附原核验状态；
- **复现输入**：`cases_snapshot`、`model_snapshot`、`population_snapshot`、`city_registry`、`air_daily`；
- **审计记录**：303 城逐值核验、60 条负新增、60 条累计下降、11 条新旧新增差异、10 个旧行政代码等。

## 目录

```text
data/
  303_city_daily/            303 个 XLSX，每个研究单元一个文件
  guangdong_monthly/         呼吸道传染病数据（三种病）.xlsx
  province_gdp/              province_context.xlsx（31 省 × 3 年）
  population/                306城市_2020七普人口_官方核验进度.xlsx
reproduction_inputs/
  cases_snapshot.csv.gz      手工清洗后的病例快照
  model_snapshot.csv.gz      迁徙、27 项气象、坐标、地域
  population_snapshot.csv    人口基线
  city_registry.csv          303 城名录
  air_daily.csv.gz           日尺度空气表（原始小时 zip 未包含）
audit/                       历史核验与异常明细
checksums.sha256             文件校验值
```

## 覆盖与缺失

| 项目 | 覆盖 |
| --- | --- |
| 日期索引 | 2020-01-03 至 2022-12-31，每城 1,094 天 |
| 病例累计/新增 | 2020-02-03（首日仅 80/303 城）至 2022-12-14 |
| 迁徙 | 2020 年缺 175 天（2020-03-16 至 09-21，4 段，最长 86 天） |
| 气象 27 项 | 2020-01-03 至 2022-12-31，完整 |
| 空气 6 项 | 总体缺失 2.11%；济源、仙桃、琼海全缺，儋州 34.3%、海东 12.4% |
| 人口 | 2020 七普固定基线；193/303 未逐条核验原始公报，1 条冲突（保定） |
| GDP | 独立省级年表，不在 53 列里 |

空单元格 = 缺失；0 = 有效观测。`新增病例` 有 60 条负值，是保留的历史修订异常；当前没有逐条质量 flag 列。详见 `KNOWN_LIMITATIONS.md`。

## 读取

```python
import pandas as pd
from pathlib import Path

files = sorted(Path("data/303_city_daily").glob("*.xlsx"))
df = pd.concat([pd.read_excel(f, sheet_name="建模数据") for f in files], ignore_index=True)
df["dataDate"] = pd.to_datetime(df["dataDate"])
print(df.shape)  # (331482, 53)
```

交付 XLSX 末尾可能有少量空行，按 `dataDate` 是否为空过滤即可。

## 复现

配套代码仓库：https://github.com/gzlab-yang/china-respiratory-multiscale-code

```bash
# 两个仓库 clone 到同一级目录
git clone https://github.com/gzlab-yang/china-respiratory-multiscale-code.git
cd china-respiratory-multiscale-code
python -m pip install -r requirements.txt
python run_all.py
```

代码做的是**产品级复现**：从 `reproduction_inputs/` 生成 303 个 XLSX。它不复现
DXY 原始数据 → `cases_snapshot` 的手工 Excel 清洗，也不复现百度/CDS 历史提取、
人口/GDP/广东整理和图 1—5 制图。全链条复现不成立，边界见代码仓库 `UPSTREAM.md`。

## 来源

原始提供方包括 DXY-COVID-19-Data（病例）、中国环境监测总站（小时空气质量）、
百度迁徙（迁徙指数）、AgERA5/CDS（气象）、第七次全国人口普查、中国统计年鉴、
广东省疾控中心公开通报。详见 `THIRD_PARTY.md`。原始第三方数据不在此仓库重分发。

## 引用与许可

引用元数据见 `CITATION.cff`。**许可证待作者确认**，见 `LICENSE-TBD.md`；
建议代码与数据分别选择许可证，第三方数据条款仍然适用。
