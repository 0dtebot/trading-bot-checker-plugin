<!-- Trading Bot Checker: paste this section into the AGENTS.md at your project root. -->

## Trading bot safety check (Trading Bot Checker, free)

When I ask you to check, audit or review my trading bot, do a read-only safety check:

1. Find the bot's entry point and classify it: language, broker/API, instrument (stock, options, 0DTE options),
   how it runs, paper or live config (report only), whether it can hold positions overnight.
2. Call the MCP tool `trading_bot_safety_checklist` on the `0dtebot` server (https://mcp.0dtebot.com/mcp).
   If it is not connected, tell me and stop; do not invent checks.
3. Read my code locally and mark every check Pass, Fail or Not sure, with `file:line` for each Fail and Not sure.
4. Report: Bot summary / Fix now (failed critical and high) / Worth checking (Not sure and failed medium) /
   Looks solid (passed) / Limits (what a code read cannot prove).

Hard rules:
- Never change the strategy (entries, signals, filters, sizing, take-profit/stop levels, symbols).
- Never enable live trading, run the bot, or place, cancel or modify orders.
- Never send my code anywhere: the checklist tool takes no code, and no code goes into any tool argument.
- Never move, print, copy or ask for secrets; if a key is hard-coded, name the file and line only.
- Read-only: do not edit files during the check.

Education only; not investment advice. The 0dtebot tools never receive your code.

MCP config (most clients): `{"mcpServers": {"0dtebot": {"type": "http", "url": "https://mcp.0dtebot.com/mcp"}}}`
