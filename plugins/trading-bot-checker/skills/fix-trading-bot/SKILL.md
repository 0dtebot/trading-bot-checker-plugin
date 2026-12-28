---
name: fix-trading-bot
description: Paid Repair Kit autopilot for the user's own Python trading bot. Needs a Repair Kit license key in the TBC_LICENSE_KEY environment variable; then follows the kit_start plan from the 0dtebot MCP server to fix safety problems (exits, reconciliation, order handling, secrets) one at a time with tests, without touching the strategy or enabling live trading.
when_to_use: The user asks to fix, repair or harden their own trading bot after a check, or mentions the Repair Kit or a license key.
argument-hint: "[path to the bot folder or main file]"
disable-model-invocation: true
---

# Fix a trading bot (Repair Kit license)

Education only; not investment advice. You are changing the user's OWN bot, in this project, with their approval.

## Hard rules (always)

1. Never change the strategy: entries, signals, filters, sizing rules, take-profit/stop levels, symbols.
   Repairs touch mechanics only (exit paths, order states, reconciliation, restarts, time, logging, secrets handling).
2. Never enable live trading. Do not flip paper/dry-run flags, change the account or endpoint, run the bot live,
   or place, cancel or modify orders. Tests must use mocks or the bot's paper/dry-run mode.
3. Never send the user's code anywhere. Kit tools take short options only; never put code, file contents,
   file paths with personal names, or logs into a tool argument.
4. Never move, print, copy or ask for secrets. Never print the license key or put it in a file in the project.
5. Before editing: make sure the project is in git with a clean commit, or make a backup copy, and say which.
   Show each diff and ask before applying it. One repair at a time, run the tests after each.

## Step 0 - license check

The kit tools (`kit_start`, `kit_diagnose`, `kit_recipe`, `kit_adapter`, `kit_tests`, `kit_changelog`) serve content
only when a valid license key is sent in the `X-License-Key` header. This plugin sends the value of the environment
variable `TBC_LICENSE_KEY`. `kit_info` and `kit_setup_help` work without a key.

Call `kit_start` first. If it is not in your tool list, or it returns `"error": "license_required"` (or another
license error), call `kit_info` for the current price and buy link, then stop and tell the user:

- Buy the Repair Kit at https://0dtebot.com/trading-bot-checker and copy the license key.
- Set it in the shell that starts Claude Code, then restart Claude Code:
  - macOS/Linux: `export TBC_LICENSE_KEY="your-key"` (add to `~/.zshrc` or `~/.bashrc` to keep it)
  - Windows PowerShell: `setx TBC_LICENSE_KEY "your-key"` then open a new terminal
- Check with `/mcp` that the `0dtebot` server is connected, then run `/fix-bot` again.

Do not ask the user to paste the key into the chat.

## Steps

1. If no fresh check exists in this conversation, run the `check-trading-bot` steps first (read-only).
2. Call `kit_start` and follow its plan exactly; it is the autopilot. Use `kit_diagnose` for the bot-type and
   broker-specific diagnosis, `kit_recipe` for each repair, `kit_adapter` for the broker glue and `kit_tests`
   for the tests, when the plan says so. Pass only the short options their schemas ask for.
3. For each repair: explain the problem in plain words, show the diff, get approval, apply, run tests, report.
4. Finish with: what changed (files), what was tested, what is left, and what the user must verify in paper mode
   before any live use. End with "Education only; not investment advice."
