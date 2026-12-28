# Trading Bot Checker for Claude Code

Check your own Python trading bot for 26 safety problems, free, inside Claude Code. With a Repair Kit license,
your Claude Code can also fix them, one change at a time, with your approval.

Our tools never receive your code: the checklist tool takes no code, and your AI reads your files on your computer.
(Your AI assistant itself handles your code under its own terms, as with any coding task.)
Education only; not investment advice. Nothing here gives trading signals or changes your strategy.

## Install (Claude Code)

In Claude Code:

```
/plugin marketplace add 0dtebot/trading-bot-checker-plugin
/plugin install trading-bot-checker@0dtebot
```

Or from your shell:

```
claude plugin marketplace add 0dtebot/trading-bot-checker-plugin
claude plugin install trading-bot-checker@0dtebot
```

Then open your bot's folder in Claude Code and run:

- `/check-bot` - free, read-only check. Report: Fix now / Worth checking / Looks solid.
- `/fix-bot` - Repair Kit autopilot (needs a license key, see below).

If another plugin uses the same command name, use the full form: `/trading-bot-checker:check-bot`.
You can also just ask: "check my trading bot".

## Repair Kit license (paid, optional)

The optional `/fix-bot` skill needs a Repair Kit license (details at https://0dtebot.com/trading-bot-checker).
Enter the key in the plugin's settings (`license_key`, stored as a sensitive value by Claude Code) when you
enable or configure the plugin. The plugin sends it to https://mcp.0dtebot.com/mcp in the `X-License-Key` header.
Leave it empty to use the free check only. Never paste the key into the chat.

## Other AI tools

- `portable/AGENTS.md` - paste into your project's `AGENTS.md`.
- `portable/.cursor/rules/trading-bot-checker.mdc` and `portable/.cursor/mcp.json` - copy into your project's `.cursor/`.
- Any MCP client: add the HTTP server `https://mcp.0dtebot.com/mcp`, for example
  `claude mcp add --transport http 0dtebot https://mcp.0dtebot.com/mcp`.

## Offline CLI (no AI needed)

```bash
pip install trading-bot-checker
trading-bot-checker path/to/your/bot
```

Open source, standard library only, runs offline: it reads your code, never runs it, and sends nothing. Source: https://github.com/0dtebot/trading-bot-checker

## What the plugin will never do

Change your strategy, turn on live trading, place or cancel orders, send your code anywhere, or move your secrets.

## Repository layout

```
.claude-plugin/marketplace.json          marketplace "0dtebot"
plugins/trading-bot-checker/
  .claude-plugin/plugin.json             plugin manifest
  .mcp.json                              0dtebot HTTP MCP server (+ optional X-License-Key)
  skills/check-trading-bot/SKILL.md      free check
  skills/fix-trading-bot/SKILL.md        Repair Kit autopilot
  commands/check-bot.md, fix-bot.md      /check-bot, /fix-bot
portable/                                AGENTS.md snippet, Cursor rule + mcp.json
```
