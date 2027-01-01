# Templates

Starter files to **adapt**, not to copy verbatim. Every `<angle-bracket>` is a placeholder you must replace with the user's real path, command, or name. Delete any section that does not apply; a short true file beats a complete-looking empty one.

| File | Use for | Notes |
| --- | --- | --- |
| [`global-AGENTS.md`](global-AGENTS.md) | Global brief (`~/.config/opencode/AGENTS.md`, `~/.claude/CLAUDE.md`, …) | Cross-project facts only. Under ~80 lines. |
| [`umbrella-AGENTS.md`](umbrella-AGENTS.md) | A product/workstream folder that holds several repos | Lanes, shared facts, ownership, open points. |
| [`project-AGENTS.md`](project-AGENTS.md) | One repo | The most common file. About a page. |
| [`NOTES.md`](NOTES.md) | State, decisions, open questions | Newest on top. Update in the same turn a decision is made. |
| [`TESTLOG.md`](TESTLOG.md) | Experiment and spike results | Newest on top. Exact errors, no secrets. |
| [`opencode.project.json`](opencode.project.json) | OpenCode project config to scope tools | Example: denies push/ssh/gh and disables extra MCP servers. Verify field names against current OpenCode docs. |
| [`SKILL.md`](SKILL.md) | A skill folder | Put it at `.opencode/skills/<id>/SKILL.md` or the global skills dir. |
| [`request.md`](request.md) | Asking another owner/session for a change | One line per request; don't edit their files yourself. |
| [`worker-task.md`](worker-task.md) | Prompt for one cheap background worker | One outcome, scope, checks, report format, do-nots. See the filled-in [`examples/worker-task-example.md`](../examples/worker-task-example.md). |
| [`CLAUDE.md`](CLAUDE.md) | One-line Claude Code bridge | `@AGENTS.md` import so `AGENTS.md` stays the only copy. Only if Claude Code doesn't pick up `AGENTS.md` on its own. |

## Notes on `opencode.project.json`

- It is a starting point for **worker / risky repos**, not something every repo needs.
- `disabled: true` MCP entries keep a globally configured server from loading in this project.
- Permission rules use the OpenCode `permissions` list with `action`, `resource`, `effect` (`allow`, `ask`, `deny`). Add or remove commands to match the project.
- If the project needs its own MCP server confined to the folder, add it under `mcp.servers` and pass the server's own root/confinement flags. Keep credentials out of the repo.
- The schema changes over time. If OpenCode rejects a field, check the docs or run the config through the tool before committing.
