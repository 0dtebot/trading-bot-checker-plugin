# Build notes (2026-12-27)

## Sources checked

- Plugin manifest, layout, userConfig, `${...}` variables, `claude plugin validate`: https://code.claude.com/docs/en/plugins-reference
- Marketplace file, plugin sources, reserved names: https://code.claude.com/docs/en/plugins/marketplace-reference.md
- Skills frontmatter, commands merged into skills, plugin namespacing `/plugin:skill`: https://code.claude.com/docs/en/skills
- MCP: plugin `.mcp.json`, `${VAR}` / `${VAR:-default}` in `url` and `headers`, credential names that read as empty: https://code.claude.com/docs/en/mcp
- Cursor rules / mcp.json: https://cursor.com/docs/context/rules and https://cursor.com/docs/context/mcp now redirect (308)
  to https://docs.grok.com/build/agents-window/rules and .../mcp, which describe `.cursor/rules/*.mdc` (frontmatter
  `description`, `globs`, `alwaysApply`), `AGENTS.md`, `.cursor/mcp.json` with `url`/`headers` and `${env:NAME}`.
- MCP server URL and tools: `site/mcp/README.md`, `site/mcp/server.json`, `site/mcp/worker.js` (read only).

## Verified

- `claude plugin validate --strict` (Claude Code 2.1.284) passes for the marketplace root, the plugin, `skills/`
  and `commands/`. Validation is read-only; nothing was installed or added to the user's config.
- All JSON files parse.
- SKILL.md fields used (`name`, `description`, `when_to_use`, `argument-hint`, `disable-model-invocation`) are in the
  documented frontmatter table; description + when_to_use well under the 1,536-char cap.
- `${TBC_LICENSE_KEY:-}` expansion in plugin `.mcp.json` headers is documented; `TBC_LICENSE_KEY` is not one of the
  credential names that read as empty.
- worker.js accepts `X-License-Key` (CORS allow-list) and lists kit tools only when a key is present.

## Assumed / not verified

- Kit tool names `kit_start`, `kit_diagnose`, `kit_recipe`, `kit_adapter`, `kit_tests`: given by the task; `KIT_TOOL_LIST`
  is referenced but not yet defined in worker.js. Update `skills/fix-trading-bot/SKILL.md` when final.
- An empty `X-License-Key` header (no key set) is treated as "no key" by the server: not tested live.
- The plugin was not loaded in a live session (`claude --plugin-dir`), so MCP connection and slash commands were not
  exercised. Bare `/check-bot` works when no other command has that name (docs state this for skills; commands assumed same).
- Removed `network` field: it needs Claude Code 2.1.328+, local CLI warned it as unknown.
- Alternative to the env var: a `userConfig` option with `"sensitive": true` referenced as `${user_config.license_key}`
  (stored in Claude Code's credential store). Not used because the task asked for an env var and an empty optional
  value was not tested.
- Cursor docs now live on docs.grok.com; the format above came from there, not from cursor.com directly.
- Repair Kit purchase link points to https://0dtebot.com/trading-bot-checker (no direct Whop checkout URL found).
- Copy: "Your code never leaves your computer" was softened to "Our tools never receive your code", because the
  user's AI assistant (Claude, Cursor model) does process the code under its own terms.
