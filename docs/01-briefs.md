# 01 · Briefs (`AGENTS.md`)

A brief is the note an agent reads before working in a folder. In OpenCode and most newer tools it is called `AGENTS.md`; Claude Code calls it `CLAUDE.md`; some tools use `GEMINI.md` or rules directories. The name changes, the idea does not. See [`07-tool-map.md`](07-tool-map.md) for exact paths.

## The layers

```text
~/.config/opencode/AGENTS.md        ← global: every session, every project
<projects>/<area>/AGENTS.md         ← area: optional, for a whole workstream
<projects>/<area>/<product>/AGENTS.md ← umbrella: product/workstream brief
<projects>/<area>/<product>/<repo>/AGENTS.md ← repo: how to work in this codebase
<repo>/<subfolder>/AGENTS.md        ← nested: only if it really differs
```

Not every level exists everywhere. Create a brief where an agent will actually be started, or where knowledge would otherwise be lost. A brief with no agent ever opened in its folder is just documentation with a confusing name.

How tools load them (OpenCode as of Jan 2027): the global file, then every `AGENTS.md` from the current folder up toward the home folder, then nested ones as the agent reads those areas. They are combined, not resolved against each other, so avoid contradictions: state facts once, at the right level.

## Global brief

**Only cross-project things.** Under ~80 lines. If a line is only true in one project, it belongs in that project.

What goes in:

- **Installed tools** the agent would not know about: what it does, where its credential lives, how to discover its commands, safe flags, one example, gotchas.
- **Where things live** if non-obvious: projects root, where workstream briefs are, the password manager name.
- **Shared conventions** that apply everywhere: never put secrets in notes; ask before publishing/deleting/spending.

What stays out: project status, architecture, product rules, people's preferences, long stories.

## Umbrella / workstream brief

For a folder that contains a product or workstream made of several repos (app, marketing, brand, framework), or for a role or area of work.

- **What this is**, two or three lines, plus a dated status if it matters.
- **Related workstreams (stay in your lane):** which neighboring areas exist, where their briefs are, what they own, and how to request changes instead of editing them.
- **Read first:** notes, plan, decisions doc, contracts.
- **Facts** that agents repeatedly get wrong, dated: legal wording, live URLs, which repo is live, which one is archived.
- **Rules:** human gates, licenses, what not to fork, brand/voice constraints that are truly non-negotiable.
- **Open points** for the human.

## Repo brief

For an agent opened in a single repository.

- **What this is** in one or two lines; who it is for.
- **Non-negotiables:** the few rules that protect the product or the users (security invariants, "agent actions are always visible", "never auto-checkout", license boundaries).
- **Read first:** architecture doc, brand doc, questions file, or the contract file. Say which doc wins if they disagree.
- **Where things are:** only the non-obvious parts of the layout.
- **Commands:** install, dev, test, typecheck, lint, build, plus "what must pass before done".
- **Rules:** real constraints only. Do not edit generated files; don't add dependencies without asking; no secrets in repo; ask before deploys.
- **Current state / open decisions:** status line ("planning only, write no code until X says go"), known gaps.

## Nested briefs

Only where the subfolder genuinely has different rules: a marketing workspace with draft-only rules, a docs app that generates its pages, a worker sandbox with fewer permissions. A three-line nested brief is fine; a copy of the parent brief is not.

Some tools inject generated blocks (for example a framework warning about version-specific docs). Leave those blocks alone; they are maintained by the tool. Check the markers before editing around them.

## Writing style for briefs

- **Start with the point.** "X is a local-first recipe app for one person" beats three paragraphs of background.
- **Use "Read first" lists.** Numbered, with one line on why each file matters.
- **Use plain paths.** Relative where possible, absolute when that is genuinely clearer.
- **Say who decides.** "Ask the owner before accounts, money or going live." Use a stable marker if several people or sessions are involved, for example `(L)` for the human and `(C)` for an agent proposal.
- **Date facts that expire.** "Status: paused, as of 1 Jan 2027." "Live services (as of 28 Dec 2026)."
- **Keep status honest.** "Built, not yet tested" and "planned" are different from "works". If something is paused or planning-only, say so in bold near the top: that is the rule agents break most often.
- **Don't include secrets.** Say where the credential is stored, never the value.

## Keeping it alive

- When the human decides something, update the affected brief and notes **in the same turn**.
- When a fact changes (a service goes live, a repo is archived, a page moves), fix the brief or remove the line. Stale "facts" are worse than no facts.
- When a doc disagrees with a brief, the detailed doc wins; then update the brief.
- When a brief passes ~150 lines, move detail into `docs/` in the repo and leave a pointer.

## Before and after

**Before** (a script, brittle):

```md
## Rules
1. Always run `npm install` first.
2. Always read src/index.ts before editing.
3. Never use any library without checking.
4. Write clean, well-tested code.
5. Remember the app is called RecipeBox.
... 40 more steps ...
```

**After** (a map, durable):

```md
# RecipeBox

Local-first recipe app for one household. Status (3 Feb 2027): beta, used daily.

## Read first
- `docs/architecture.md`: data model and sync. If this file disagrees with it, the doc wins.
- `QUESTIONS.md`: open decisions for the owner.

## Where things are
- `app/`: desktop UI
- `core/`: parsing and scaling; pure functions only
- `sync/`: optional server sync; off by default

## Commands
- `pnpm test`, `pnpm typecheck`, `pnpm build` must pass before a change is done.
- `pnpm dev` runs the desktop app locally.

## Rules
- Recipes are plain files the user owns. No lock-in, no telemetry.
- Don't add a dependency without asking.
- Ask before changing anything in `sync/` that touches accounts or hosting.
```

The second one is shorter, tells the agent what it cannot infer, and will still be right next month.
