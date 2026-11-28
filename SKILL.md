---
name: tradingagents-report
description: 使用 TradingAgents Report 托管 MCP 生成、查找和比较研究报告，分析模拟持仓，拟定调仓方案，并按明确指令提交模拟订单、核对成交。需要把筛股结果转成报告，或结合同行估值、财报与组合敞口复核结论时，可联用 tradingview-quantitative。
---

# TradingAgents Report

从用户当前要求的那一步开始。复用对话里已经选定的上市标的、分析日期、报告 ID 和订单条件。把报告原评级、后续证据得出的关注顺序、模拟账户中的实际成交分别标明出处和时间。

## 选择工作流

| 用户要做什么                                                                     | 打开对应参考文件并执行                                                                                                                 |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 生成英文原报告、找回或比较已有报告、看研究额度、给自选股安排复核顺序             | [研究报告](references/research-reports.md)                                                                                             |
| 用条件筛股后送进研究台、以财报和同行数据更新关注顺序、验证报告信号或设置监测条件 | [与 TradingView 配合](references/tradingview-handoff.md)。取得候选或外部证据后，按用户要求继续生成或比较报告                           |
| 将报告转为模拟交易草案、查持仓、算减仓股数、执行指定订单、核实成交或复盘绩效     | [模拟账户](references/paper-portfolio.md)。需要 ETF 穿透或风险分析时，同时使用 [TradingView 工作流](references/tradingview-handoff.md) |

“总结报告”优先读已有任务。“做个调仓方案”交付估算和假设。“按这个方案在模拟账户执行”沿用已确定的参数，逐笔处理授权范围内的订单。用户只要求保留某张挂单时，将其原订单 ID 带入对账。

## 连接与交付

使用当前客户端发现的托管 `tradingagents-report` MCP 工具和参数。下文使用工具短名。检查 MCP 的 `isError`，并读取返回的结构化数据或 `content[].text` 里的 JSON。收到响应后，按业务字段判断报告或订单的状态。

需要为 Codex 配置连接时，使用下面的端点，按客户端提示完成 OAuth。

```sh
codex mcp add tradingagents-report --url https://mcp.tradingagentsreport.com/mcp
codex mcp login tradingagents-report
```

涉及量化研究时，从当前环境的技能目录按名加载 `tradingview-quantitative`，再按交接流程选模式。两个连接可独立使用。遇到缺失工具、权限或数据时，明确影响了哪项结论，继续交付有依据的结果。账户操作只使用此服务的模拟账户。
