# 07 · Tool map

The patterns in this repo were built and tested with OpenCode on Windows, but they are tool-agnostic: a global note, per-project briefs, notes, skills, scoped config, worktrees. Only the file names and locations change.

**Paths below are a starting point as of Jan 2027. Tools move things. If a path is missing, check the tool's docs or config folder, or ask the user.**

## Quick map

| Pattern | OpenCode | Claude Code | Codex | Cursor | Gemini CLI |
| --- | --- | --- | --- | --- | --- |
| Global brief | `~/.config/opencode/AGENTS.md` | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | Global rules in settings / `AGENTS.md` support | `~/.gemini/GEMINI.md` |
| Project brief | `AGENTS.md` (falls back to `CLAUDE.md` if no `AGENTS.md`) | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md`, `.cursor/rules/*.mdc` | `GEMINI.md` |
| Nested brief | Any `AGENTS.md` in a subfolder, loaded when read | `CLAUDE.md` in subfolders | `AGENTS.md` in subfolders | `.cursor/rules` scoping | `GEMINI.md` in subfolders |
| Project config | `opencode.json` or `opencode.jsonc`; also `.opencode/opencode.json` | `.claude/settings.json`, `.mcp.json` | `.codex/config.toml` / `~/.codex/config.toml` | `.cursor/mcp.json`, rules | `.gemini/settings.json` |
| Global config | `~/.config/opencode/opencode.json(c)` | `~/.claude/settings.json` | `~/.codex/config.toml` | `~/.cursor/` | `~/.gemini/settings.json` |
| Skills | `.opencode/skills/<id>/SKILL.md`; global `~/.config/opencode/skills/`; also reads `~/.claude/skills` and `.agents/skills` | `.claude/skills/<id>/SKILL.md`; global `~/.claude/skills/` | `~/.codex/skills/` (verify current path) | Skills / rules (verify) | `.gemini/` skills or extensions (verify) |
| Commands | `.opencode/commands/<name>.md`; global `~/.config/opencode/commands/` | `.claude/commands/<name>.md` | Prompts / custom prompts (verify) | `.cursor/commands/` (verify) | `.gemini/commands/*.toml` (verify) |
| Subagents | `agents` in config, `agents/<name>.md` | `.claude/agents/<name>.md` | Config profiles (verify) | — | — |

"Verify" means check the tool's current docs before relying on it. The visiting agent is usually best placed to do that for the tool it is running in.

## OpenCode specifics (verified Jan 2027)

**Instructions.** OpenCode loads `~/.config/opencode/AGENTS.md`, then every `AGENTS.md` from the current workspace folder up toward the home folder (for workspaces outside home it stops at the project root). Nested `AGENTS.md` files are discovered as the agent reads those areas. They are **combined, not resolved**: avoid contradictions; put each fact at the right level. In a folder without `AGENTS.md`, `CLAUDE.md` is used as a fallback (and `~/.claude/CLAUDE.md` if no global `AGENTS.md` exists). Extra instruction files can be listed in config under `"instructions": [...]`.

**Config.** Project: `opencode.json` / `opencode.jsonc` at the repo root or `.opencode/opencode.json`. Global: `~/.config/opencode/opencode.json(c)`. Configs merge from global outward to project; project config can add or restrict tools for that project only.

**Permissions and policies.** `permissions` (allow / ask / deny per action and resource, e.g. `shell` with `git push*`) can be set globally, per project, or per agent. `policies` hard-deny things broader config cannot override (providers, tool use). Useful for worker agents and risky repos.

**MCP.** Under `"mcp": { "servers": { ... } }` in config: `local` (command + args) or `remote` (url, headers). A server can be disabled per project with `"disabled": true` (the template points disabled ones at a command that exits immediately). Project-only MCP servers can also be enabled here, with file access confined via the server's own flags where available.

**Skills.** `.opencode/skills/<id>/SKILL.md` in a project, or `~/.config/opencode/skills/` globally. OpenCode also reads `~/.claude/skills`, `~/.agents/skills`, `.claude/skills`, `.agents/skills`. Frontmatter `description` is what makes a skill discoverable. Supporting files sit beside `SKILL.md` and are read on demand.

**Commands.** Markdown prompt templates in `.opencode/commands/<name>.md` (or global). Reference arguments with `$ARGUMENTS`; frontmatter can set a description and model.

**Agents / subagents.** Defined in config under `"agents"` (mode `subagent` or primary) or as files; each can have its own model, prompt, and permissions. Good for cheap parallel workers or read-only reviewers.

**Worktrees.** Configurable via `"worktree": { "directory": ... }`; a common pattern is to keep them outside the project tree.

## Applying this to another tool

1. Ask the tool (or its docs) where it loads global and project instructions, config, skills, and commands.
2. Put the same content in those places. The content is portable; only the filename changes.
3. If the tool lacks skills or subagents, skip those patterns. Briefs, notes, and folder layout still work with nothing but files and a shell.
4. If the user uses several tools (common), pick one canonical instruction file per project (`AGENTS.md` is the widest-supported name), and let tools with other names read or symlink to it. Never maintain two copies of the same brief.
