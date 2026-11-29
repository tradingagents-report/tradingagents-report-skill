# TradingView 研究交接

## 选择流程和数据接入

从宿主的技能目录定位 `tradingview-quantitative`。缺少该技能时，向用户提供[安装指引](../SKILL.md#tradingview-quantitative)。已安装时，读取其 `SKILL.md`、下表对应参考文件及 `references/analysis-framework.md`。先确定问题、交易所和代码、市场时区、币种、截止日和数据窗口。使用任务实际所需的工具，以当前客户端公布的参数为准。

| 需求                               | `tradingview-quantitative` 流程和工具                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 全市场筛选、因子排序               | `references/opportunity-screening.md`。预设榜单按 `tradingview_get_metadata` 和 `tradingview_get_leaderboard` 查询。自定义筛选用 `tradingview_get_screener_filter_options`、`tradingview_get_screener_presets` 查条件和字段组，再调用 `tradingview_screen_assets`。用 `tradingview_get_quote_batch` 和 `tradingview_get_ohlcv_batch` 复核入围标的。                                 |
| 已知股票的盈利、同行估值和财报复盘 | `references/equity-research.md`。以 `tradingview_search_market` 确认上市标的，用 `tradingview_get_financials` 和 `tradingview_get_financial_history` 核对口径。已知名单通过 `tradingview_get_screener_columns` 和 `tradingview_get_symbol_data_batch` 批量取相同字段，单批最多 50 只。财报时间可用 `tradingview_get_earnings_calendar` 辅助查找，披露时间以公司公告或监管申报为准。 |
| 组合风险和 ETF 穿透                | `references/portfolio-risk.md` 和 `references/options-and-etf.md`。从已核实的账本或用户给定的持仓起步，用批量报价、标准 OHLCV 和必要的汇率对齐组合数据。用 `tradingview_get_etf` 读取 ETF 披露持仓。期权查同一参考文件，先用 `tradingview_get_options` 确认合约，再按合约代码查报价。                                                                                               |
| 事件与宏观                         | 财报前后用 `references/event-study.md`，对齐事件时间、标的与基准的前后窗口。市场广度、轮动和宏观数据用 `references/market-macro-research.md`。                                                                                                                                                                                                                                      |
| 信号、策略和执行可行性             | 提取原报告中的触发规则，用 `references/signal-validation.md` 验证。完整策略用 `references/strategy-research.md`。价差、滑点和成交条件用 `references/execution-analysis.md`。                                                                                                                                                                                                        |
| 条件监测、自选研究排期             | 用 `references/monitoring-and-alerts.md` 定义信号，用最新行情或财报日历计算本次状态。研究排期结合 `list_watchlist`、已有报告和日历，按近期财报、报告时效及待验证问题排序。                                                                                                                                                                                                          |

筛选和组合风险优先调用所需的托管 `tradingview_*` MCP 工具。缺少所需工具或连接不可用时，这两个流程可使用已授权的 `tvapi` 0.2.0 及以上版本。先检查 `tvapi --version`、`tvapi status`，再用小请求验证数据权限与额度。股票池扫描的 CLI 请求显式给出 `market`、`lang`、范围、排序和字段。其他量化流程使用托管 MCP。需要配置连接时查量化技能的 `references/mcp-install.md`，由用户在宿主中授权。

尊重速率限制，按工具返回的重试指引处理。记录缺失的工具、行情、财报或覆盖范围，继续交付可独立完成的报告摘要、公司披露核验、账户对账或用户给定估价的试算。TradingAgents Report 的 `get_fundamentals` 提供公司身份，`get_ta_summary` 提供报价与时段快照。定量结论采用能核实的资料和覆盖范围。

## 筛选和行业样本

1. 固定股票池、市场、流动性门槛、因子、排除条件、排序和截止日。以美股为例，可将盈利增长定义为 TTM 稀释 EPS 同比增长，估值定义为正的 TTM 市盈率。单列上年亏损、接近零基数及缺失值。
2. 在约定股票池内按同一行业分类汇总有效、可比的估值，先计算行业中位数和样本数，再应用盈利增长、估值折价和跑赢条件。记录正值筛选规则、缺失和负值排除。手选可比组另列名称、成员、中位数及可比性理由。
3. 比较三个月收益时公布实际起止日。个股与标普 500 价格指数使用同一对已经收盘的交易日，个股价格做拆股调整并维持价格收益口径。超额收益等于个股区间收益减基准区间收益，以百分点表示。使用 SPY 作为代理时注明代理及两边的派息处理。停牌或缺失端点的标的单列。
4. 记录数据总数、实际分页、拉取范围、时间和排序。自定义 MCP 扫描检查 `structuredContent.data` 与 `structuredContent.totalCount`。普通 CLI 扫描检查 `data.data[]` 与 `data.totalCount`。已知名单检查批量结果中的缺失代码、空字段和部分成功。用 CLI 查询已知名单时读取 `data.data[].values`、`data.partial` 与 `data.missing[]`。按实际覆盖范围出表，注明分页缺口、样本偏差及其对排名的影响。用个股报价和已收盘 OHLCV 复核头部候选，必要时用财报核对关键因子。

## 财报核验和原报告对照

1. 使用截至分析日已公开的公司披露或监管申报，记录财报期末日、披露日、链接和币种。历史分析仅使用当时已知的资料。TradingView 财务字段注明季度或 TTM，以及数据对应日期。标出跨来源差异及其原因，如摊薄口径、财年长度、复权或披露时间。
2. 净利润、稀释 EPS、经营现金流、资本开支及自由现金流使用一致期间。现金资本开支以正的支出金额列出，统一自由现金流等于经营现金流减现金资本开支。需要拼接滚动现金流时，用上个完整财年加本期累计、减上年同期累计，并保留可复算的原始期间。若采用公司定义的自由现金流，注明调整项。仅由分期 EPS 拼接的滚动值标记为近似值。
3. 并列个股、行业和手选可比组的同口径估值。已知名单可用相同字段做一次批量查询，再用公告和行情核对关键数字。写清增长的比较基数，按证据解释现金转化、估值折价、催化剂或原假设受到的影响。
4. 同一行保留原报告任务 ID、分析日期和 Portfolio Manager 最终评级，附本次关注顺序、关键分歧和一项足以改变顺序的条件。证据不足时可并列或暂缓排序。原研究任务依[报告工作流](research-reports.md)和实际 `start_analysis` 参数提交，TradingView 和财报证据随交付物引用为补充分析。

## 组合、信号和监测

- **组合与 ETF。** 以同一账户币种和明确的汇率时间换算，按交易日匹配已收盘的同口径价格序列，说明时差、覆盖权重、样本数和现金假设。ETF 穿透敞口等于个股直接权重加上各 ETF 的组合权重乘其披露的该股权重。检查 ETF 披露日期、返回持仓数、`holdings_count` 与已覆盖权重。持仓列表被截断时单列未覆盖部分。对冲击情景列出价格、汇率假设和净值影响。
- **信号。** 先固定筛选范围、触发、退出、持有期和头寸规则，再使用已经收盘的历史样本复核。列出基准、样本量、交易次数、回撤、覆盖缺口、样本外结果和手续费、价差及滑点敏感性。若原报告同时要求放量或收盘确认，分别验证量价条件。
- **监测。** 给出指标来源、对比期间、基线、阈值、检查频率、冷却期和通知条件。价格与技术条件用批量报价、已收盘 OHLCV 或 `tradingview_get_ta`。财报、新闻及事件用日历、新闻或价格事件。宿主有调度能力且用户明确要求提醒时，提交实际配置并回传任务标识。按次检查时交付规则和本次状态。调度不可用时标明提醒尚未建立。

## 回传证据和交付

每个标的交接交易所和代码、币种、截止日和时区、行情日期或财报期间及披露日、指标定义与数值单位、基准与有效样本数、覆盖或数据缺口、来源、排位依据和待验证问题。来源写明工具或 CLI 命令，财报附原链接。将实测值、计算结果和解释分别标明。报告或模拟方案可以引用这些字段。模拟账户或订单以服务端读取结果为准。

简短结果用量化技能的 `references/output-templates.md` 在对话中交付。正式量化报告按其 `references/visual-report.md` 写 JSON，再用量化技能根目录下的 `scripts/render_research_board.py` 生成可移植 HTML，在回复中附结论和看板路径。报价查询、明确要求简答、数据连接不可用或运行环境无法渲染时，用对话交付能够验证的范围。
