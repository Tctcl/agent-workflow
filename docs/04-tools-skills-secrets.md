# 04 · Tools, skills, and secrets

## What tools an agent has

In rough order of preference:

1. **Built-in tools:** read/write/edit files, search, shell. Almost everything can be done with these.
2. **CLIs on the machine:** scriptable, testable, easy to give exact flags. Best for anything repeatable or automatable.
3. **MCP servers:** useful when they expose structured tools an agent can call directly (a library catalogue, a CRM, a browser). Not required when the same thing has a good CLI.
4. **Skills:** packaged know-how loaded only when relevant. For long procedures or domain quirks, not for basic coding.
5. **Subagents:** extra parallel or isolated workers. Use deliberately; see [`05-delegation-and-verification.md`](05-delegation-and-verification.md).

Prefer a CLI when the task is "run this and read the result". Use an MCP server when the tool is inherently stateful or the structured calls are much safer. Test both when unsure; either is fine.

Tools also split by role: the orchestrator's harness plans and reviews while a different harness's CLI runs the cheap workers in the background. That pattern, with commands, is in [`08-orchestration-and-models.md`](08-orchestration-and-models.md).

## Write tool notes once, globally

When a CLI is installed, add a short entry to the **global brief**. It is the only thing loaded in every session, so keep it tight.

```md
**`toolname`** — one line: what it does.
- Auth: service-account file at `<path>`; env var `<VAR>` is set by the wrapper, so plain
  `toolname ...` just works. Never copy the key into a repo.
- Projects/sites: `<name-a>`, `<name-b>`.
- Discover: `toolname --help`, `toolname commands --output json`,
  `toolname command <path> --output json`.
- Safe reads: `toolname report overview --site <name-a> --days 28 --output json`.
- Writes: add `--dry-run` first; destructive commands need `--yes`.
- Gotchas: trailing slash matters in `--site`; no `-o` shorthand.
```

The agent can then discover the rest itself. Deeper docs, if they exist, are linked from the project brief or the tool's repo, not pasted into the global note.

## Discover before you run

Many CLIs ship no local docs. Teach the agent to ask the tool:

- `tool --help`, `tool <subcommand> --help`
- `tool commands --json` (save huge output to a file and grep or filter it; don't dump it into context)
- `tool commands --filter <word>` if supported
- `tool <group> --help` for subcommand trees

Then try a read-only call on a small input and check the shape of the output before using it for real.

## Agent-safe defaults

When a tool supports them, put the safe flags in the global note so every agent uses them:

- JSON output (`--output json`, `-o json`) for parsing, table output for humans.
- Non-interactive (`--no-input`, `--yes` only where intended).
- Read-only mode (`--read-only`) for reads.
- Dry run (`--dry-run`) before any write or destructive command.
- Explicit confirmation (`--yes`) only for the destructive commands you actually mean.
- Confinement: read/write roots for tools that can touch files.

If a tool has no safe mode, say so in its note and make the human gate do the work.

## Scoping tools per project

Global tools are convenient but too broad for workers or risky repos. Most agent tools let a project-level config add or remove capabilities.

In OpenCode, a repo can have an `opencode.json` that:

- disables heavyweight MCP servers for this project (mark them `"disabled": true` and give them a command that exits immediately);
- denies shell commands such as `ssh *`, `scp *`, `gh *`, `git push*`;
- denies subagents;
- enables a project-only MCP server confined to this folder (for example a local tool with read/write roots set to the workspace).

See [`templates/opencode.project.json`](../templates/opencode.project.json) and the explanation in [`templates/README.md`](../templates/README.md). Keep the file in the repo and say why it exists in the repo brief, so no one "cleans it up".

Other tools have equivalents: settings files, permission rules, MCP config files. Check your tool's docs; the names differ, the idea does not.

## Skills

A skill is a folder with a `SKILL.md` and optional scripts or references. Only the name and description are shown to the agent until it decides the skill is relevant; then the body is loaded. Use them to keep the brief lean.

When to make a skill:

- A procedure is long, repeated, and has real gotchas.
- Domain knowledge is too big for a brief and not needed on every task.
- You already wrote the same instructions twice.

When not to:

- One-off task. Just do it.
- Something the model already does well (basic git, standard test commands).
- A rule that must always apply. That belongs in the brief, not in a skill that may never load.

Layout (OpenCode):

```text
.opencode/skills/
└─ pdf-forms/
   ├─ SKILL.md
   ├─ references/
   │  └─ field-map.md
   └─ scripts/
      └─ fill.py
```

```md
---
name: pdf-forms
description: Fill and verify PDF forms. Use when asked to fill out, flatten, or extract fields from a PDF form.
---

# PDF forms

Read `references/field-map.md` before touching a form.

1. Inspect fields with `scripts/inspect.py <file>`.
2. Fill, then render a page and look at it.
3. Never overwrite the original; write `*.filled.pdf` next to it.
```

The description is the trigger; write it in the words a user would say. The body is the procedure. Supporting files are paths relative to `SKILL.md`. Skills can be global (`~/.config/opencode/skills/`) or per repo (`.opencode/skills/`). OpenCode also reads `~/.claude/skills/` and `.agents/skills/` for compatibility.

## Commands

Repeated prompts are worth turning into a slash command (a small Markdown template). Example: a marketing workspace with `/draft <channel> <topic>`, `/reply <file>`, `/next`, `/log <file> <url>`. The command body names the files to read, the rules, and exactly where to save the output.

Keep commands thin: they point at the brief and docs; they do not duplicate them.

## Secrets

The rule everywhere: **notes say where a credential lives; they never contain it.**

- Global or project briefs: "token is in the password manager under '…'", "read from `~/.config/tool/config.json`", "env var `TOOL_API_KEY` is set by the wrapper".
- Repos: `.env` files are git-ignored; `.env.example` lists names only. Real secrets live in the password manager, the OS keychain, or server environment.
- Never paste keys into `AGENTS.md`, `NOTES.md`, `TESTLOG.md`, commits, issues, chat, screenshots, or generated docs.
- Do not copy a credential from one place to another to "make it easier". If a key has been shared in chat or committed, treat it as leaked and rotate it.
- Give agents the narrowest credential that does the job when you can (scoped tokens, per-service keys, read-only where possible).

If the agent writes a file that ends up with a secret in it, stop, remove it, and tell the human to rotate. Don't just delete the line and move on.
