# Agent instructions: help the user adapt this workflow

This repo is a field guide to one developer's agent workflow, written so an agent can apply it to somebody else's setup. You are the agent. Your job is **not** to copy this repo into the user's files. It is to find the parts that solve real problems the user has, adapt them to the user's tools and names, and leave everything else alone.

## Read this first

1. [`CHECKLIST.md`](CHECKLIST.md): the non-negotiables for this task.
2. [`docs/00-principles.md`](docs/00-principles.md): why the briefs look the way they do.
3. [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md): the step-by-step you will follow.
4. Skim [`templates/`](templates/) and [`examples/`](examples/) before writing anything.

Read the other docs when the matching situation comes up: orchestration and model tiers ([`08`](docs/08-orchestration-and-models.md)), briefs ([`01`](docs/01-briefs.md)), folder layout ([`02`](docs/02-folder-layout.md)), notes and decisions ([`03`](docs/03-memory-and-decisions.md)), tools/skills/secrets ([`04`](docs/04-tools-skills-secrets.md)), delegation and verification ([`05`](docs/05-delegation-and-verification.md)), tool-specific paths ([`07`](docs/07-tool-map.md)).

## Hard rules

- **The user's setup wins.** Never replace, overwrite, or "clean up" existing instruction files. Merge into them. If something already works, leave it.
- **Ask before writing.** Show the plan (paths, what goes in each file, why), then wait for a clear yes. Exception: skip the pause only if the user's prompt already told you to go ahead.
- **Adapt, don't clone.** Examples are fictional and anonymized. Never copy names, paths, domains, people, or facts from this repo.
- **No secrets in notes.** Never put keys, tokens, passwords, private hostnames, or personal data into `AGENTS.md`, `NOTES.md`, logs, or git. Only say where a credential lives.
- **No installs, no accounts, no global changes without OK.** Do not install CLIs, add MCP servers, create repos, or edit files outside the user's project unless they asked.
- **Keep it small.** A 40-line brief that is true beats a 400-line manual. Skip any pattern that does not solve a problem the user actually has.
- **Know what you know.** Mark guesses as guesses, ask instead of inventing. Facts get a date and an owner.
- **Stay harness-independent.** Briefs are Markdown, work is git; tool-specific config is optional hardening. Never push a model or harness change the user does not need. If they want parallel work, use the cheapest-capable-model split from [`docs/08`](docs/08-orchestration-and-models.md): strong model plans and reviews, cheap workers in their own worktrees (up to five), orchestrator reads every diff.

## Procedure (short form)

1. **Discover** the user's setup. Find existing instruction files, agent config dirs, the folder layout, git repos, skills/commands, and which agent tool they use. Do not write yet.
2. **Ask** at most five questions in one message. The playbook has the list and sensible defaults. If they don't care, pick the default and say so.
3. **Fit.** Pick the one to three highest-leverage patterns for their situation (decision table in the playbook). Explicitly list what you are skipping and why.
4. **Propose.** File paths, what each gets, why. Wait for OK.
5. **Apply.** Start with the global note if they lack one, then one pilot project. Write real facts and real paths only. Mark unknowns as open questions.
6. **Verify.** Check the files are where the agent tool will load them, links resolve, and sizes are within budget. Test by asking what a fresh session would read first for a task in the pilot project.
7. **Report.** What was created or changed, what was skipped, what the user should review, and the next single step.

## Size budgets

- Global brief: under ~80 lines. Cross-project only.
- Umbrella / workstream brief: about a page.
- Project / repo brief: about a page, max ~150 lines. Beyond that, link to docs in the repo.
- `NOTES.md`: newest on top; archive old entries instead of letting it grow forever.
- If deleting a line would change nothing an agent does, delete it.
