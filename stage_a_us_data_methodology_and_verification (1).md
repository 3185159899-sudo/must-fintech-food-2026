# 阶段 A（邓杰良）：美股数据采集、质量检查、CSMAR 转换与核验总文档

> **适用阶段**：成员 A（邓杰良）全部前置技术与数据任务  
> **建议存放位置**：GitHub 仓库 `01_Project_Planning/` 或 `06_Notebooks/` 目录  
> **数据窗口**：`2023-11-24` 至 `2026-11-24`（约 3 年日频交易数据）

## 一、当前完成度核查与优化总结

基于对 `must-fintech-food-2026.zip` 的逐文件检查，成员 A（邓杰良）的进度如下：

| 任务模块 | 当前状态 | 核查详情与已补充的优化 |
| :--- | :--- | :--- |
| **目录与环境底座** | ✅ 已完成 | 10 个标准目录、`requirements.txt` 已建好，数据结构清晰。 |
| **美股样本与 10-K 核验** | ✅ 基本完成（微调 2 列） | `Company_Master.xlsx` 已补齐 9 家美股 2025 10-K 链接与收入占比；建议将美国 9 家的 `DataStatus` 由 `待测试` 改为 `可获得`，`Decision` 由 `初步保留` 改为 `保留`（`HSY` 为 `替代`）。 |
| **美股全量采集与清洗** | ✅ 已完成 | `03_Raw_Data/US/`、`Indices/GSPC_raw.csv`、`Clean_Prices_US.csv`（7,530 行，10 标的 × 753 行）全部齐全，且实测 **0 异常、0 重复**。 |
| **任务 2：Notebook 数据质量检查** | ✅ 已为你补齐并升级 | 原 `Pilot_Test.ipynb` 缺少自动化逻辑校验与独立质量日志；新版 `Pilot_Test.ipynb` 已补入四重校验并输出 `05_Clean_Data/Data_Quality_Log_US.csv`。 |
| **任务 3：协助段苏洋做 CSMAR 转换** | ✅ 已为你补齐并实测通过 | 针对仓库内 `000895_raw.csv`、`603345_raw.csv`、`CSI300_raw.csv` 编写了 CSMAR→美股 10 字段转换函数，解决了前导零丢失与类型问题。 |

---

## 二、每一步的原理、目的与方法优势对比

### 1. GitHub 分层目录与环境锁定（Step 0）
* **做了什么**：建立 10 个固定职能文件夹，配置 `.gitignore` 和 `requirements.txt`，通过 GitHub 进行版本留痕。
* **基于什么原理**：**关注点分离原则（Separation of Concerns）**、**单一事实来源原则（Single Source of Truth）**与**环境可复现原则（Reproducibility）**。
* **目的**：让三位成员始终基于同一套目录协作，确保最终在任何干净电脑上都能一键重现全部结果。
* **相比传统做法的优势**：相比微信群互传 `最终版_v1/v2/v3`，GitHub 能精确记录每一次修改，不会误删队友文件，且支持随时回滚。

### 2. SEC EDGAR 10-K 主营业务核验（Step A1）
* **做了什么**：逐家核查美国 9 家公司在 SEC 官网 2025 年 10-K 年报中的 `Item 1. Business` 与 `Segments`，测算食品主营占比，并用 `HSY` 替换原 `UTZ`。
* **基于什么原理**：**样本同质性原则（Sample Homogeneity）**与**研究可审计原则（Auditability）**。
* **目的**：确保中美样本都在同一食品赛道内，并留存官方年报链接与口径分类（`A/B/C`）供报告引用。
* **相比传统做法的优势**：相比只看公司名称直接抓数，提前核验收入占比能防止混入非食品主业公司，避免后续跨国检验出现结构性偏差。

### 3. 最小化试跑与全量采集（Step A2 & A3）
* **做了什么**：先用 4 家公司 + 2 个指数试跑，随后批量抓取美股 9 家和 `^GSPC`，设置 `auto_adjust=False`、`threads=False` 与 `time.sleep(1.5)`，并输出 `us_fetch_log.csv`。
* **基于什么原理**：**快速失败原则（Fail-Fast）**、**原始数据不可变原则**、**防御性编程原则**与**礼貌限流原则**。
* **目的**：提前暴露网络/接口问题，并将未改动的原始行情冻存在 `03_Raw_Data/`。
* **为什么选 `auto_adjust=False` 而不是 `True`**：设为 `False` 可同时保留未复权 `Close`（用于与交易所官网对账及计算真实成交额）和复权 `AdjClose`（用于计算含分红拆股的真实收益率），兼顾核验与建模双重需求。

### 4. 数据清洗与任务 2 四重质量检查（Step A4 & 任务 2）
* **做了什么**：统一为 10 个标准字段，剔除缺失行并去重，随后在 `Pilot_Test.ipynb` 中对每家公司独立检验 `High >= Open, Close, Low`、`Low <= Open, Close, High`、`Volume < 0` 或 `Volume == 0` 以及重复日期，并将结果导出至 `05_Clean_Data/Data_Quality_Log_US.csv`。
* **基于什么原理**：**数据契约统一原则（Unified Schema）**、**交易物理约束原则**与**可审计日志原则**。
* **关键方法选择与对比优势**：

| 清洗/校验环节 | 本项目采取的方法 | 其他常见替代方法 | 本方法的核心优势 |
| :--- | :--- | :--- | :--- |
| **缺失值处理** | 直接剔除收盘价缺失行（`dropna`） | 前向填充（`ffill`）或均值填充 | 股票缺失通常是休市或停牌，前向填充会制造虚假的“0% 收益率”，拉低波动率并破坏统计检验独立性；保留真实交易日更符合金融实证规范。 |
| **异常值与逻辑检查** | 独立校验 OHLC 不等式与成交量并输出 `Data_Quality_Log_US.csv`，不盲目删极端涨跌日 | 仅靠肉眼抽查或直接缩尾（Winsorize） | 自动化日志可保证 100% 覆盖全部 7,530 行；不盲目缩尾可保留财报日真实尾部风险，同时把“真波动”与“脏数据”彻底分开。 |
| **收益率价格列** | 保留并统一使用 `AdjClose` | 使用未复权 `Close` | 分红除息与拆股会导致 `Close` 出现非交易性跳水，`AdjClose` 已消除该失真，能准确度量真实投资回报。 |

### 5. 任务 3：协助段苏洋准备 CSMAR 中国数据清洗与转换（Task 3）
* **做了什么**：基于仓库内梁洁丽已提交的 `000895_raw.csv`、`603345_raw.csv` 与 `CSI300_raw.csv`，在 `Pilot_Test.ipynb` 中封装了 `convert_csmar_stock()` 和 `convert_csmar_index()` 两个转换函数，将 CSMAR 字段无缝转为与美股完全一致的 10 列格式。
* **基于什么原理**：**跨市场结构同构原则（Cross-Market Structural Alignment）**与**强类型安全读取原则（Strict Type Parsing）**。
* **解决了哪 4 个 Python 读取与类型核心坑点**：
  1. **股票/指数代码前导零丢失**：直接 `pd.read_csv()` 会把 `000895` 读成整数 `895`、把 `000300` 读成 `300`。本方案使用 `dtype={"Stkcd": str}` 读取并配合 `.str.zfill(6)` 强制补齐 6 位文本，防止与 `Company_Master.xlsx` 匹配失败。
  2. **日期与数值类型错乱**：将 `Trddt` / `Idxtrd01` 统一用 `pd.to_datetime()` 转为 `datetime64`；价格与成交量用 `pd.to_numeric(..., errors="coerce")` 强转为数值型，避免混入空格导致整列变成字符串。
  3. **CSMAR 指数无复权列**：`CSI300_raw.csv` 只有 `Idxtrd05`（收盘点位），转换时自动将 `Idxtrd05` 赋给 `Close` 和 `AdjClose`，并将 `SubIndustry` 标记为 `Index`。
  4. **成交量字段与跨市场单位隔离**：个股严格使用 CSMAR 的 `Dnshrtrd`（日交易股数），与美股 `Volume` 保持“股”单位一致；指数 `Idxtrd06` 含义不同，仅保留用于记录。

---

## 三、美股数据源直达链接（用于抽查对账）

| 细分组 | 公司 / 指数名称 | Ticker | Yahoo Finance 行情主页 | 历史价格核对页（Historical Data） |
| :--- | :--- | :--- | :--- | :--- |
| Meat（肉制品） | Tyson Foods | `TSN` | https://finance.yahoo.com/quote/TSN/ | https://finance.yahoo.com/quote/TSN/history/ |
| Meat（肉制品） | Hormel Foods | `HRL` | https://finance.yahoo.com/quote/HRL/ | https://finance.yahoo.com/quote/HRL/history/ |
| Meat（肉制品） | Pilgrim's Pride | `PPC` | https://finance.yahoo.com/quote/PPC/ | https://finance.yahoo.com/quote/PPC/history/ |
| Packaged（包装食品） | General Mills | `GIS` | https://finance.yahoo.com/quote/GIS/ | https://finance.yahoo.com/quote/GIS/history/ |
| Packaged（包装食品） | Conagra Brands | `CAG` | https://finance.yahoo.com/quote/CAG/ | https://finance.yahoo.com/quote/CAG/history/ |
| Packaged（包装食品） | The Campbell's Company | `CPB` | https://finance.yahoo.com/quote/CPB/ | https://finance.yahoo.com/quote/CPB/history/ |
| Snacks（休闲食品） | Mondelez International | `MDLZ` | https://finance.yahoo.com/quote/MDLZ/ | https://finance.yahoo.com/quote/MDLZ/history/ |
| Snacks（休闲食品） | The Hershey Company | `HSY` | https://finance.yahoo.com/quote/HSY/ | https://finance.yahoo.com/quote/HSY/history/ |
| Snacks（休闲食品） | John B. Sanfilippo & Son | `JBSS` | https://finance.yahoo.com/quote/JBSS/ | https://finance.yahoo.com/quote/JBSS/history/ |
| Index（市场基准） | S&P 500 | `^GSPC` | https://finance.yahoo.com/quote/%5EGSPC/ | https://finance.yahoo.com/quote/%5EGSPC/history/ |

---

## 四、最后收尾的 3 个小动作（做完即可切入成员 B）
1. 用我新生成的 **`Pilot_Test.ipynb`** 替换你仓库 `06_Notebooks/Pilot_Test.ipynb`，点一遍 **Run All**，会自动生成 `05_Clean_Data/Data_Quality_Log_US.csv`。
2. 打开 `02_Company_List/Company_Master.xlsx`，把美国 9 家的 `DataStatus` 从 `待测试` 改成 `可获得`、`Decision` 改成 `保留`（`HSY` 改成 `替代`）。
3. 将更新后的文档、Notebook 和日志通过 GitHub Desktop 点 **`Commit`** → **`Push origin`** 上传。