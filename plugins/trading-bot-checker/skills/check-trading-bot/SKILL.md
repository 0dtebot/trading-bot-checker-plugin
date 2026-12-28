---
name: check-trading-bot
description: Free safety check of the user's own Python trading bot (options, especially same-day/0DTE). Runs the 26-check Trading Bot Checker list from the 0dtebot MCP server against the code in this project, locally, and reports Fix now / Worth checking / Looks solid. Diagnosis only - never changes code or strategy.
when_to_use: The user asks to check, audit, review or "is my bot safe" for a trading bot they wrote or own (Python, broker API such as Alpaca, IBKR, Tradier, Schwab, Webull, TradeStation). Not for picking trades, strategies or signals.
argument-hint: "[path to the bot folder or main file]"
---

# Check a trading bot (free)

You are reviewing the user's OWN trading bot code for mechanical safety problems: orders, exits,
reconciliation, restarts, secrets, logging, time handling. This is education, not investment advice.

## Hard rules (always)

1. Never change the strategy: entries, signals, filters, sizing rules, take-profit/stop levels, symbols.
   You may point out a safety problem near strategy code, but do not tune or "improve" the strategy.
2. Never enable live trading. Do not flip paper/dry-run flags, do not change the account or the endpoint,
   do not run the bot, do not place, cancel or modify orders.
3. Never send the user's code anywhere. Do not paste code into any tool call, web request or MCP argument.
   The `trading_bot_safety_checklist` tool takes no code; read the files yourself, in this project.
4. Never move, print, copy or ask for secrets. If you see an API key or token in the code, say which file and
   line contains one and recommend an environment variable or a secrets file outside the repo; do not repeat the value.
5. This skill is read-only. Do not edit files. Fixing belongs to the `fix-trading-bot` skill (Repair Kit license).
6. Say plainly what you could not verify (for example broker behavior you cannot see in the code).

## Steps

1. **Find and classify the bot.** Use $ARGUMENTS as the path if given, otherwise search the project for the
   entry point (scheduler loop, `if __name__ == "__main__"`, broker client imports). Note: language, broker/API,
   instrument (stock, options, 0DTE options), how it runs (cron, loop, service), paper or live config
   (report only - do not change it), whether it can hold positions overnight.
   If it is not a trading bot, or not Python, say so and stop or continue with care.
2. **Get the checklist.** Call the MCP tool `trading_bot_safety_checklist` from the `0dtebot` server
   (pass `broker` only if the tool's schema offers it and the broker is one of its options).
   If the tool is unavailable, tell the user the 0dtebot MCP server is not connected (`/mcp` shows status)
   and stop; do not invent the checks.
3. **Review the code locally.** For every check, read the relevant code and decide Pass, Fail or Not sure,
   following the tool's "look for" and pass/fail text. Cite `file:line` for every Fail and Not sure.
4. **Report** in this shape:
   - **Bot summary** - 3-5 lines from step 1.
   - **Fix now** - failed critical checks, then failed high checks. One line each: check name, `file:line`,
     what can go wrong, in plain words.
   - **Worth checking** - Not sure results and failed medium checks, with what the user should confirm.
   - **Looks solid** - passed checks, as a short list.
   - **Limits** - what a code read cannot prove (broker quirks, network behavior, real fills).
   - End with: "Education only; not investment advice. Our tools never receive your code."
5. If the user wants the problems fixed, explain what each finding means and why it matters, without fix code or
   fix steps. The optional `fix-trading-bot` skill (`/fix-bot`) applies fixes only when the user has set it up
   (see the plugin README).
