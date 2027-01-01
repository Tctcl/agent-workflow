# How I agent

**A workflow you can steal, written so your agent can apply it to your setup.**

I run coding agents (mostly OpenCode) across ~35 git repos every day. No hidden memory, no giant framework: small notes on disk, a folder tree that makes sense, a few tools, and clear rules about what needs a human.

This repo is the map of that workflow. It is written for **your agent**, not for you to read cover to cover.

## Send it to your agent

Paste this into Claude Code, OpenCode, Codex, Cursor, or whatever you use:

> Read https://github.com/Tctcl/agent-workflow and follow the `AGENTS.md` there. Adapt the parts that fit my setup. Ask before you write or change anything.

Or clone it and open the folder:

```sh
gh repo clone Tctcl/agent-workflow
```

Your agent will inspect your existing setup first, ask a few questions, propose a small plan, and only then write files.

## What's inside

| Path | For | What |
| --- | --- | --- |
| [`AGENTS.md`](AGENTS.md) | the agent | Procedure: read → discover → ask → propose → apply → report |
| [`CHECKLIST.md`](CHECKLIST.md) | the agent | Do / don't before calling it done |
| [`docs/00-principles.md`](docs/00-principles.md) | both | Why briefs are maps, not scripts |
| [`docs/01-briefs.md`](docs/01-briefs.md) | both | `AGENTS.md` at every level: what goes in, what stays out |
| [`docs/02-folder-layout.md`](docs/02-folder-layout.md) | both | Many repos in one folder tree ("monorepo without a monorepo") |
| [`docs/03-memory-and-decisions.md`](docs/03-memory-and-decisions.md) | both | Notes, decisions, handover, open questions |
| [`docs/04-tools-skills-secrets.md`](docs/04-tools-skills-secrets.md) | both | CLIs, MCPs, skills, scoped access, secrets |
| [`docs/05-delegation-and-verification.md`](docs/05-delegation-and-verification.md) | both | Worker agents, worktrees, human gates, verifying work |
| [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md) | the agent | Step by step: how to fit this to the user's setup |
| [`docs/07-tool-map.md`](docs/07-tool-map.md) | the agent | OpenCode / Claude Code / Codex / Cursor / Gemini equivalents |
| [`templates/`](templates/) | both | Starter files to adapt, not to copy verbatim |
| [`examples/`](examples/) | both | Anonymized, fictional examples of every file type |

## The idea in seven lines

1. **Truth on disk, not in memory.** Sessions don't remember; files do.
2. **A brief is a map, not a script.** Tell the agent where to look and what not to touch. Let it figure out how.
3. **Pointers beat copies.** Link to the README, doc, or source instead of repeating it; duplicated truth drifts.
4. **One level, one job.** Root → area → umbrella/product → repo → nested. Only where someone will actually open an agent.
5. **Facts are dated, decisions have an owner, proposals are marked.** Unknowns stay unknown.
6. **Tools are discovered, not assumed.** Credentials live in a password manager; notes only say where.
7. **The human signs.** Money, accounts, publishing, deleting, deploying: ask first.

## What this is not

- Not a framework, plugin, or config dump. Nothing to install.
- Not a rulebook to enforce on your agent. Strict instructions make smart models worse. Keep only rules you would actually enforce.
- Not a copy of someone's private files. Every example is anonymized and fictional; nothing secret, personal, or client-specific is in this repo.

Take what is useful, drop the rest. PRs and better ideas welcome.

*By [Tctcl](https://github.com/Tctcl) · Jan 2027 · MIT*
