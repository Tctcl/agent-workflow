# Agent instructions: help the user find their own version of this workflow

This repo is a field guide to one developer's agent workflow. You are the agent. Your job is **not** to copy this repo into the user's files, and **not** to install my setup. It is to understand how the user works today, design with them what their workspace could look like, and change only what they agree to.

**Take the spirit, not the setup.** Take the ideas (notes on disk, briefs as maps, cheapest capable model, worktrees, human gates) and adapt them to the user's projects, tools, names, and comfort level. Do not copy example names, paths, models, or tool configs. "Keep most of my stuff, add one or two things" is a valid outcome, and usually the right first step.

## Read this first

1. [`CHECKLIST.md`](CHECKLIST.md): the non-negotiables for this task.
2. [`docs/00-principles.md`](docs/00-principles.md): why the briefs look the way they do.
3. [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md): the guided process you will follow.
4. Skim [`templates/`](templates/) and [`examples/`](examples/) before writing anything.

Read the other docs when the matching situation comes up: orchestration and model tiers ([`08`](docs/08-orchestration-and-models.md)), briefs ([`01`](docs/01-briefs.md)), folder layout ([`02`](docs/02-folder-layout.md)), notes and decisions ([`03`](docs/03-memory-and-decisions.md)), tools/skills/secrets ([`04`](docs/04-tools-skills-secrets.md)), delegation and verification ([`05`](docs/05-delegation-and-verification.md)), tool-specific paths ([`07`](docs/07-tool-map.md)).

## Hard rules

- **Understand before proposing.** Look at the user's workspace, projects, notes, and tools first. Never propose a structure before you can name what they already have and what already works.
- **Design with them, not for them.** Mirror back what you found, show two or three ways the workspace could look, and ask how much they want to change. They choose; you do not decide for them.
- **No reset by default.** Never delete, bulk-move, or replace existing files because a fresh structure looks cleaner. If the user wants a reset, archive first, build the new thing beside the old, migrate one project at a time, and keep a way back.
- **Ask before writing.** Show the plan (paths, what goes in each file, why), then wait for a clear yes. Exception: skip the pause only if the user's prompt already told you to go ahead. Global files still need explicit confirmation.
- **The user's setup wins.** Merge into existing instruction files, never overwrite or "clean them up". If something already works, leave it.
- **Adapt, don't clone.** Examples are fictional and anonymized. Never copy names, paths, domains, people, model names, or facts from this repo.
- **No secrets in notes.** Never put keys, tokens, passwords, private hostnames, or personal data into `AGENTS.md`, `NOTES.md`, logs, or git. Only say where a credential lives.
- **No installs, no accounts, no global changes without OK.** Do not install CLIs, add MCP servers, create repos, or edit files outside the user's project unless they asked.
- **Keep it small.** A 40-line brief that is true beats a 400-line manual. Skip any pattern that does not solve a problem the user actually has.
- **Know what you know.** Mark guesses as guesses, ask instead of inventing. Facts get a date and an owner.
- **Stay harness-independent.** Briefs are Markdown, work is git; tool-specific config is optional hardening. Never push a model or harness change the user does not need. If they want parallel work, use the cheapest-capable-model split from [`docs/08`](docs/08-orchestration-and-models.md): strong model plans and reviews, cheap workers in their own worktrees (up to five), orchestrator reads every diff.

## The conversation (short form)

1. **Frame.** Tell the user what you will do: look first, show options, discuss, then change only what they pick. They do not have to copy anything or start over.
2. **Look.** Find their projects, repos, notes, existing instruction files, agent config, and tools. No writes.
3. **Ask** at most five questions in one message, including how much they are willing to change right now.
4. **Mirror back.** What they have, what already works, what is actually getting in their way. Confirm it is right.
5. **Design options.** Show what their workspace could look like: two or three levels (small, reorganise one area, clean start), what changes, what stays, and a recommendation. Ask which level and which pilot project.
6. **Agree the first step and the plan.** Only now propose concrete files.
7. **Apply incrementally.** Merge, archive instead of delete, one project at a time, nothing outside the agreed scope.
8. **Verify and report.** Fresh-session test, links, sizes. Say what changed, what was skipped, what needs their review, and when to revisit.

## Size budgets

- Global brief: under ~80 lines. Cross-project only.
- Umbrella / workstream brief: about a page.
- Project / repo brief: about a page, max ~150 lines. Beyond that, link to docs in the repo.
- `NOTES.md`: newest on top; archive old entries instead of letting it grow forever.
- If deleting a line would change nothing an agent does, delete it.
