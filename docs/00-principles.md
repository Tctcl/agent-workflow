# 00 · Principles

## The shift: briefs are maps, not scripts

Older advice treated `AGENTS.md` like a script: do step 1, then step 2, never do X, always use Y. With today's models that often backfires. They follow a bad rule even when the situation in front of them says otherwise, miss what is actually there, and spend attention on instructions they don't need.

What works instead:

- **The model brings general ability.** Coding, shell, git, reading unfamiliar code, looking things up, testing.
- **The brief brings local truth.** Where things are, what this project is, which constraints are real, who decides.
- **Tools bring access.** Files, CLIs, MCP servers, skills, subagents.
- **The human brings judgment on risk.** Money, accounts, other people, anything public.

The brief does not need to teach the agent how to program. It needs to orient it and keep it out of trouble.

A good test for any line in a brief: **if this line were missing, what would the agent get wrong?** If the answer is "nothing, it would just figure it out", delete it.

## Eight principles

### 1. Truth on disk, not in memory
Every session starts blank. Whatever the next session needs to know must be in a file: a brief, notes, a handover doc, a plan. Chat history is not a storage medium.

That also means the agent should write things down *when they happen*: a decision made, a fact confirmed, a dead end found. "Update the notes in the same turn" beats "remember to write it up later".

### 2. A brief is a map, not a script
Tell the agent where things live, what to read first, what the non-negotiables are, how to check its work. Let it read the actual README, source, `--help`, or docs for the rest.

Why: model knowledge goes stale, projects have their quirks, and a smart agent with the real source in front of it makes better choices than one following yesterday's recipe.

### 3. Pointers beat copies
Link to the file that owns a fact instead of repeating it. Duplicated docs drift, and then nobody knows which version is true.

If two docs disagree, say which one wins, and fix the other one. In practice: "If anything here disagrees with `docs/architecture.md`, the detailed doc wins and this file gets updated."

### 4. Layered and local
Different facts belong at different levels:

- **Global:** only what is true across every project. Tools, credential locations, shared conventions.
- **Area / umbrella:** what this workstream is, who owns what, which repos are off-limits.
- **Repo:** how to build, test, and not break this thing.
- **Nested:** only when a subfolder genuinely works differently.

Agents load the briefs above the folder they are opened in, and discover deeper ones when they read those areas. Put each fact as close as possible to where it applies.

### 5. Facts are dated, decisions have an owner, proposals are marked
"Live as of 3 Feb 2027", "decided by the owner on 12 Feb", "proposal, not decided", "unknown, ask the owner". This one habit stops agent suggestions from silently turning into "facts" in the next session.

Unknowns stay unknowns. Never fill a gap with an invention.

### 6. Least privilege, explicit gates
An agent drafting a post is fine. An agent *posting* it is a decision. Name the things that always need a human: money, accounts, DNS, deploys, publishing, sending, deleting, merging to main, installing paid services.

Where possible, enforce it with config (disabled MCP servers, denied shell commands, confined file roots) instead of relying on the model to remember a rule.

### 7. Small is a feature
A brief that fits on a page gets read. A 500-line manual gets skimmed, or worse, obeyed. Move long know-how into repo docs or a skill. Keep the brief as the index.

If a rule only says "be careful" or "write clean code", it is noise. Keep rules you would actually enforce.

### 8. Cheapest model that can do the job
Use the cheapest model that can reliably finish the task. A strong model plans, debugs, and reviews; cheap models implement bounded tasks in their own worktrees, up to five at a time. Read every diff, run the checks, and escalate when a worker fails twice. Don't marry a model or a harness: switch whenever something cheaper or better appears. The full pattern, commands included, is in [`08-orchestration-and-models.md`](08-orchestration-and-models.md).

## What belongs in a brief

- What this is, in one or two lines, and its status if it matters.
- **Read first:** the two to five files or docs an agent must see before touching anything.
- **Where things are:** a short map of directories or the pieces that are not obvious.
- **Commands:** how to run, test, typecheck, build; what must pass before a change is done.
- **Hard rules:** real constraints (don't fork X, never commit Y, ask before Z).
- **Boundaries:** which repos or surfaces belong to someone else.
- **Open questions** for the human.

## What does not belong

- Tutorials or step-by-step methods the model can figure out.
- Copies of content that already lives in the README, docs, or comments.
- Exhaustive inventories that rot within a week.
- Secrets, tokens, private hostnames, personal data.
- Generic advice ("think step by step", "test your code", "be careful").
- Rules for a problem the project does not have.

## A note on tools

CLIs first, MCP servers when they add something, skills for long or repeated know-how, background workers for parallel or bounded work. But none of that is the point of this repo: the point is that the notes on disk let any agent, in any tool, find the right thing and do the right thing. File names can change; the patterns carry over. See [`04-tools-skills-secrets.md`](04-tools-skills-secrets.md), [`08-orchestration-and-models.md`](08-orchestration-and-models.md), and [`07-tool-map.md`](07-tool-map.md).
