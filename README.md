# How I agent

**How I run coding agents: a strong orchestrator, cheap workers in parallel, briefs on disk, and no lock-in to any model or harness.**

I work across ~35 git repos with coding agents every day. No hidden memory, no giant framework: small notes on disk, a folder tree that makes sense, a handful of tools, and clear rules about what needs a human.

This repo is the map of that workflow, written so **your agent can apply it to your setup** — and so a human can read it and steal whatever fits.

> **The one rule:** always use the cheapest model that can reliably do the task. Pay for thinking where thinking is the bottleneck; use fast, cheap models for everything else. Switch tools and models whenever something cheaper or better appears.

## The setup right now

*As of Jan 2027. An example, not a prescription — swap the names when prices or quality move.*

| Role | What I use |
| --- | --- |
| Orchestrator | **Claude Code + Opus 5.6** — plans, splits work, does the hard reasoning, reviews every diff |
| Workers | **OpenCode CLI + DeepSeek V4.1 Flash** — bounded tasks, background, up to **5 in parallel** |
| Isolation | One git worktree + branch per worker; workers never push or merge |
| Third harness | **Antigravity (Gemini)** — planning on new builds, second opinions |
| The glue | `AGENTS.md` briefs, `NOTES.md`, worktrees, human gates |

I'm harness-independent: mostly Claude Code and OpenCode, Antigravity when it fits. The files are the contract, not the tool.

## Start here

**If you're a human,** read these three, in order:

1. [`docs/00-principles.md`](docs/00-principles.md) — why briefs are maps, not scripts
2. [`docs/08-orchestration-and-models.md`](docs/08-orchestration-and-models.md) — the cheapest-capable-model rule, orchestrator + workers, the exact commands
3. [`docs/01-briefs.md`](docs/01-briefs.md) — what actually goes in an `AGENTS.md`

Then steal from [`templates/`](templates/) and skim [`examples/`](examples/).

## Send it to your agent

Paste this into Claude Code, OpenCode, Antigravity, Codex, Cursor, or whatever you use:

> Read https://github.com/Tctcl/agent-workflow and follow the `AGENTS.md` there. Adapt the parts that fit my setup. Ask before you write or change anything.

Or clone it and open the folder:

```sh
gh repo clone Tctcl/agent-workflow
```

Your agent will inspect your existing setup first, ask a few questions, propose a small plan, and only then write files. It will not install anything or overwrite what already works.

## What's inside

**Start here**

- [`docs/00-principles.md`](docs/00-principles.md) — eight principles; what a brief is for and what it is not
- [`docs/08-orchestration-and-models.md`](docs/08-orchestration-and-models.md) — orchestration, model tiers, worker prompts, escalation, cost guardrails

**The workflow**

- [`docs/01-briefs.md`](docs/01-briefs.md) — `AGENTS.md` at every level: what goes in, what stays out
- [`docs/02-folder-layout.md`](docs/02-folder-layout.md) — many repos in one folder tree ("monorepo without the monorepo")
- [`docs/03-memory-and-decisions.md`](docs/03-memory-and-decisions.md) — notes, decisions, handover, open questions
- [`docs/04-tools-skills-secrets.md`](docs/04-tools-skills-secrets.md) — CLIs, MCPs, skills, scoped access, secrets
- [`docs/05-delegation-and-verification.md`](docs/05-delegation-and-verification.md) — human gates, lanes, review, verifying "done"

**For the agent doing the adaptation**

- [`AGENTS.md`](AGENTS.md) — its procedure: read → discover → ask → propose → apply → verify → report
- [`CHECKLIST.md`](CHECKLIST.md) — do / don't before calling it done
- [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md) — step by step, with a symptom → pattern table
- [`docs/07-tool-map.md`](docs/07-tool-map.md) — Claude Code / OpenCode / Antigravity / Codex / Cursor / Gemini equivalents
- [`templates/`](templates/) — global, umbrella, and project briefs; notes; worker prompt; scoped OpenCode config; skill; request file
- [`examples/`](examples/) — anonymized, fictional examples of each, including [`walkthrough.md`](examples/walkthrough.md): one task end to end with three workers

## The idea in eight lines

1. **Truth on disk, not in memory.** Sessions don't remember; files do.
2. **A brief is a map, not a script.** Say where to look and what not to touch; let the agent figure out how.
3. **Pointers beat copies.** Link to the README or source instead of repeating it; duplicated truth drifts.
4. **One level, one job.** Root → area → umbrella → repo → nested. Only where an agent is actually opened.
5. **Facts are dated, decisions have an owner, proposals are marked.** Unknowns stay unknown.
6. **Tools are discovered, not assumed.** Credentials live in a password manager; notes only say where.
7. **The human signs.** Money, accounts, publishing, deleting, deploying — ask first.
8. **Cheapest model that can do the job.** Strong model plans and reviews; cheap models implement in parallel worktrees; escalate after two failures.

## FAQ

**Does this only work with OpenCode?**
No. It is harness-independent. Briefs are Markdown, work is git, workers are CLI runs. I use Claude Code, OpenCode, and Antigravity; the same files drive all of them. See [`docs/07-tool-map.md`](docs/07-tool-map.md).

**Do I need MCP servers?**
No. Most things are plain CLIs plus shell. MCP is there when it makes a task safer or simpler, not because it's on a checklist.

**How do you run five agents without chaos?**
One task per worker, one worktree per task, disjoint folders, scoped permissions, a bounded prompt with done criteria. The orchestrator reads every diff and runs the checks at the merge boundary. Workers never push or merge. Five is a cap, not a target — only as many as you can review.

**Won't cheap models make a mess?**
Cheap models fail at ambiguity and long feedback loops, not at coding. Give them a precise task, a short feedback loop, and a review gate. If a worker fails twice, the orchestrator escalates or does it itself. The full loop is in [`docs/08`](docs/08-orchestration-and-models.md).

**Can I use this with just one tool?**
Yes. The orchestrator session can spawn cheap subagents or background runs of the same harness. Briefs, notes, worktrees, and gates work either way.

**Is this a framework I install?**
No. Nothing to install, no plugin. It's files and conventions. Take what works, delete the rest.

## What this is not

- Not a rulebook to enforce on your agent. Strict scripts make smart models worse. Keep only rules you would actually enforce.
- Not a copy of someone's private files. Every example is anonymized and fictional; nothing secret, personal, or client-specific is in this repo.
- Not finished. The workflow changes as the tools and prices change.

Take what is useful, drop the rest. PRs and better ideas welcome.

*By [Tctcl](https://github.com/Tctcl) · Jan 2027 · MIT*
