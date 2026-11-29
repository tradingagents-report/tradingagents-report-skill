# TradingAgents Report skill

Generate and compare TradingAgents Report research, plan portfolio changes, and reconcile paper-trading fills. For stock screening, peer valuations, and portfolio risk, see [Optional quantitative research](#optional-quantitative-research).

## Install in Codex

From your project root, use Node.js 22.20 or later to install the skill for Codex.

```sh
npx skills add https://github.com/tradingagents-report/tradingagents-report-skill --agent codex
```

Projects that already track this skill as a Git submodule can initialize their existing checkout with `git submodule update --init`. Connect the hosted TradingAgents Report MCP if your Codex client has yet to set it up.

```sh
codex mcp add tradingagents-report --url https://mcp.tradingagentsreport.com/mcp
codex mcp login tradingagents-report
```

Open the project in Codex and invoke `$tradingagents-report`. For example, ask it to summarize three existing English reports in Chinese, or draft a paper rebalance and estimate the resulting cash weight. [Workflow instructions](SKILL.md)

## Optional quantitative research

TradingView workflows in this repository use [`tradingview-quantitative`](https://github.com/hypier/tradingview-skills/blob/main/tradingview-quantitative/SKILL.md), an independent agent skill maintained by hypier. It analyzes TradingView market data inside your coding agent without opening the official TradingView website. TradingAgents Report can generate reports and manage your paper portfolio on its own.

To add the quantitative skill, run this command from the same project root.

```sh
npx skills add hypier/tradingview-skills/tradingview-quantitative
```

After installation, follow the [publisher’s setup guide](https://www.tradingviewapi.com/skills/#installation) to connect market data. Then try asking your agent to use `tradingview-quantitative` to screen stocks by earnings growth and `tradingagents-report` to research two candidates.
