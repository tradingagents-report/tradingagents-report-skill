# TradingAgents Report skill

Generate and compare TradingAgents Report research, plan portfolio changes, and reconcile paper-trading fills. Pair the skill with `tradingview-quantitative` for screening, peer valuation, and portfolio risk.

## Install in Codex

From the root of your project, clone this repository into its skill directory.

```sh
git clone https://github.com/tradingagents-report/tradingagents-report-skill.git .agents/skills/tradingagents-report
```

If your project already declares this repository as a Git submodule, initialize it with `git submodule update --init`. Connect the hosted MCP if your Codex client has yet to set it up.

```sh
codex mcp add tradingagents-report --url https://mcp.tradingagentsreport.com/mcp
codex mcp login tradingagents-report
```

Open the project in Codex and invoke `$tradingagents-report`. For example, ask it to summarize three existing English reports in Chinese, or draft a paper rebalance and estimate the resulting cash weight. The TradingView skill is installed separately and is optional for report and paper-account workflows. [Workflow instructions](SKILL.md)
