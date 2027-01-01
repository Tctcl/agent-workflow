# Example: briefs (fictional)

Everything here is made up for illustration. Do not copy names or paths — adapt the shape.

## A repo brief

```md
# Pantry

Local-first recipe and shopping-list app for one household. Status (3 Feb 2027): beta, used daily on two laptops.

## Non-negotiables

- Recipes are plain Markdown files the user owns. No proprietary database, no lock-in.
- No telemetry, no accounts, no network calls unless the user turns on sync.
- `sync/` touches hosting and accounts: ask the owner before changing anything there.

## Read first

- `docs/architecture.md` — data model, file format, sync design. If this file disagrees with it, the doc wins and this file gets updated.
- `QUESTIONS.md` — open decisions for the owner.
- `docs/voice.md` — UI copy style (plain, short, no exclamation marks).

## Where things are

- `app/` — desktop UI (Tauri + React)
- `core/` — parsing, scaling, unit conversion; pure functions, no I/O
- `sync/` — optional server sync, off by default
- `docs/` — architecture, decisions, voice

## Commands

```sh
pnpm install
pnpm dev          # run the desktop app
pnpm test         # unit tests (core + app)
pnpm typecheck
pnpm build
```

`test`, `typecheck`, and `build` must pass before a change is done.

## Rules

- No new dependency without asking; prefer the standard library and what is already installed.
- Never edit generated files under `app/src-tauri/gen/`.
- Ask the owner before: deploying, changing `sync/` accounts, adding a paid service.
- Secrets live in the password manager or local `.env`, never in git or notes.

## Current state

- Shopping-list sharing works locally; sync prototype exists in `sync/` but is not deployed.
- Notes and decisions: `NOTES.md`.
```

## An umbrella (workstream) brief

```md
# Pantry — workstream brief

Pantry is the recipe app. This folder is the whole workstream: the app repo, the marketing workspace, and the shared brand folder.
Status (3 Feb 2027): beta. One session owns this folder; the owner decides accounts, money, and anything public.

## Related workstreams (stay in your lane)

- **Studio site** — brief at `../studio-site/AGENTS.md`. Owns the public landing page. Don't edit it; wanted copy changes go to `requests/studio-site.md`.
- **Shared brand repo** — brief at `../brand/AGENTS.md`. Owns logo and fonts. Don't edit; request changes through the owner.

## Read first

- `NOTES.md` — decisions, open points, state. Update it in the same turn the owner decides something.
- `app/AGENTS.md` — how to work in the app repo.
- `marketing/AGENTS.md` — draft-only rules for posts.

## Facts (as of 3 Feb 2027)

- The app repo `app/` is canonical; `_old-prototype/` is reference only, do not edit.
- Marketing is drafts only: the owner posts. No agent posts, replies, or signs up anywhere.

## Open points (for the owner)

- When to turn on the public beta waitlist — not decided.
```
