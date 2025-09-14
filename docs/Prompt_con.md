

好的！我先帮你把“现成可用/可改造”的开源项目和数据源找全；如果还不满足，再给你一份可直接交给 Claude Coding 的 PRD + 技术方案（含 MCP/一键部署思路）。

# 一、GitHub 上值得参考的现成项目 / 库

* **macropage（China Macroeconomic Dashboard）**：用 Streamlit 做的中国宏观看板，包含宏观、收益率曲线、失业率、**70 城房价指数**等，带 GitHub Actions 定时更新（TuShare & 财政部曲线），近一年仍在更新，适合直接 Fork 二开。([GitHub][1])
* **AkShare**（数据接口库）：Python 开源金融/宏观数据接口，覆盖 **LPR、宏观杠杆率、NBS 多项指标** 等；文档完备、社区活跃。([GitHub][2])
* **pychinamoney**：面向中国货币网的小工具，示例直接拉 **LPR（1Y/5Y）**。可作为抓取利率的最小实现参考。([GitHub][3])
* **gopup**：集合了中国宏观（GDP、CPI、PPI、PMI、存准率、M2、外储等）与舆情/指数等接口，适合做宏观+舆情联动分析原型。([GitHub][4])
* **Finance MCP / AKShare MCP Server**：把 TuShare 或 AkShare 封成 **Claude 的 MCP 服务器**，便于在 Claude Coding 里“用指令调用数据”。（示例项目与第三方目录页）([GitHub][5])

> 房价专项：如果你只看 70 城新房/二手房价格指数，国家统计局官方月度稿源清晰，可直接对接（英文页也有固定表格）。([国家统计局][6])

# 二、如果 GitHub 不够：权威/好用的数据源与看板

* **国家统计局（NBS）**：70 城房价月报、CPI/PPI、PMI、人口等核心口径，适合做“权威口径基线”。([国家统计局][6])
* **世界银行（WDI）**：人口、城镇化、劳动力、储蓄投资率等长期序列；配套 GitHub/Databank 可批量下载。([World Bank Open Data][7])
* **TuShare Pro**：中国市场金融与部分宏观接口（需申请 token），HTTP/SDK 两用。([Tushare][8])
* **国务院英文站/统计稿**：有时会汇总 70 城价格阶段性走势，便于快速复核口径与趋势论述。([国务院][9])

# 三、给 Claude 的最小可行 PRD（V1）

**产品目标**
做一套“中国宏观-人口-利率-房地产”联动分析看板与数据层，可复用在策略研究/月报；支持自动拉数、回测与快照导出。

**核心场景**

1. 研究员打开网页 → 选择时间区间/口径 → 一键生成：

* 宏观总览（GDP 同比、CPI/PPI、M2、社零、规模以上工业、失业率）；
* 利率曲线（LPR、SHIBOR、国债到期收益率）与“**名义-实际利率**”拆分；
* 人口与地产（总人口/出生率/城镇化，**70 城新房&二手房价格指数**）。

2. 导出日报/周报图表（PNG/PDF）与数据（CSV/Parquet）。
3. 支持“指标-注释-口径来源”溯源卡片（hover 显示数据口径与来源链接）。

**指标与口径（V1）**

* 利率：LPR(1Y/5Y+)（中国货币网 / AkShare）、SHIBOR、国债收益率曲线（财政部/交易所/AkShare）。([GitHub][3])
* 房价：NBS 70 城新房/二手房价格指数（环比/同比/累积同比）。([国家统计局][6])
* 人口：总人口、出生率、自然增长率、城镇化率（WDI/NBS）。([World Bank Open Data][7])
* 宏观：GDP、CPI、PPI、PMI、M2、社零、固定资产投资（AkShare/TuShare/NBS/WDI 兜底）。([GitHub][2])

**交付件**

* 前端看板（Streamlit 或 Next.js + ECharts）；
* 数据层（DuckDB/SQLite 本地 + 可选 Postgres 云端）；
* 任务编排（GitHub Actions/cron）每日或每周更新；
* Claude MCP 接口：`akshare_mcp_server` 或自建 `finance-mcp`（封装常用查询）。([GitHub][10])

# 四、技术方案（Claude 友好，一键起步）

**技术栈**

* 采集：AkShare +（可选）TuShare Pro HTTP；特殊口径直接请求 NBS/世界银行。([GitHub][2])
* 存储：DuckDB（列存、免服务）＋ Parquet（版本化）；
* 服务：FastAPI（/api/series、/api/chart、/api/snapshot）；
* 前端：Streamlit（快）、或 Next.js（美观可扩）；
* 调度：GitHub Actions（定时拉数，生成快照 & 推送到 gh-pages）。([GitHub][1])
* MCP：接入 **AKShare MCP**（或基于其 README 改造），让 Claude 直接“问数据”。([GitHub][10])

**数据表（示意）**

* `series_meta(code, name, source, unit, freq, adjust, note)`
* `series_point(code, date, value, rev, ingest_ts)`
* `city_price(city, date, new_idx, used_idx)`（70 城）
* `yield_curve(date, tenor, cnbond, note)`

**关键接口（示例）**

* `GET /api/series?code=CPI_YOY&start=2015-01&freq=M`
* `GET /api/lpr?tenor=5Y&start=2018-01`（封装 chinamoney/AkShare）([GitHub][3])
* `GET /api/houseprice70?scope=new|used&city=BEIJING`（NBS 口径）([国家统计局][6])

**更新策略**

* 高频（月更/日更）：LPR、SHIBOR、收益率曲线、70 城价格（按官方发布时间）；
* 低频（年更/季更）：人口、GDP；
* 失败重试、数据口径校验（与上期差分、阈值报警）。

**可选增强**

* “名义→实际”利率转换（减 CPI 同期同比）；
* “地产-利率-人口”三维联动回归/Granger 因果测试；
* 摘要生成（Claude 根据最新快照输出月评）。

# 五、落地路径（给你“开箱即用”的门到门指引）

1. **先用现成看板**：Fork `macropage`，填 TuShare Token，跑通 Actions，观察 70 城与利率页面是否满足你口味。([GitHub][1])
2. **补齐口径**：用 AkShare 拉不到的数据，就从 **NBS/世界银行** 直接拉；把口径说明写入 `series_meta.note`。([国家统计局][6])
3. **接入 Claude**：部署 `akshare_mcp_server`（或 FinanceMCP）→ 在 Claude Desktop 的 MCP 配置里登记 → 用自然语言触发数据查询与画图。([GitHub][10])
4. **二期（建模）**：加入回归/因果，做“利率变化 → 房价滞后响应”专题与“人口/城镇化 → 地产需求”专题（指标都在上面数据层里）。

---

如果你愿意，我可以**直接为你生成一个 `claude.md` 项目启动文件**（含：数据口径清单、MCP 指令、开发待办、Actions 模板、Streamlit 原型）并打包为 zip；或者先把 `macropage` 按你的需求“加栏目 + 改主题 + 接 MCP”。你更想从哪个起步？

[1]: https://github.com/AFAN-LIFE/macropage?utm_source=chatgpt.com "AFAN-LIFE/macropage: China Macroeconomic Dashboard"
[2]: https://github.com/akfamily/akshare?utm_source=chatgpt.com "AKShare is an elegant and simple financial data interface ..."
[3]: https://github.com/songjian/pychinamoney?utm_source=chatgpt.com "songjian/pychinamoney: 获取中国货币网数据Python 包。"
[4]: https://github.com/justinzm/gopup?utm_source=chatgpt.com "justinzm/gopup - 微博指数,宏观数据，利率数据，货币汇率"
[5]: https://github.com/guangxiangdebizi/FinanceMCP?utm_source=chatgpt.com "guangxiangdebizi/FinanceMCP: 这是一个金融领域相关的 ..."
[6]: https://www.stats.gov.cn/english/PressRelease/202407/t20240716_1955646.html?utm_source=chatgpt.com "Sales Prices of Commercial Residential Buildings in 70 ..."
[7]: https://data.worldbank.org/?utm_source=chatgpt.com "World Bank Open Data | Data"
[8]: https://tushare.pro/?utm_source=chatgpt.com "Tushare数据"
[9]: https://english.www.gov.cn/archive/statistics/202505/19/content_WS682ab589c6d0868f4e8f2a7b.html?utm_source=chatgpt.com "China's home prices continue to stabilize in April"
[10]: https://github.com/ttjslbz001/akshare_mcp_server?utm_source=chatgpt.com "ttjslbz001/akshare_mcp_server"
