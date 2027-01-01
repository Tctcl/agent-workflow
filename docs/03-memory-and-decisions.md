# 03 · Memory, decisions, and handover

Sessions end. Context is lost. The next agent only knows what is written down. These files are the memory.

## The small set that carries a project

| File | Answers | Update when |
| --- | --- | --- |
| `AGENTS.md` | How to work here: what it is, where things are, rules, commands. | Something structural changes or a fact expires. |
| `NOTES.md` (or `docs/handover.md`) | What is true, what was decided, what is open, what's next. | Every session that changed state or got a decision. |
| `docs/plan.md`, `docs/decisions.md`, `QUESTIONS.md` | The thinking and the open decisions for the human. | Decisions are made or questions are answered. |
| `TESTLOG.md` | What was tried, what worked, exact errors. | Every run of an experiment or spike. |

You rarely need all of them. A tiny project needs a brief. A long-lived workstream needs a brief plus notes. Use what fits.

## Notes (`NOTES.md`)

Newest section on top. One section per date or topic. Keep entries short and checkable.

```md
# Notes

## 3 Feb 2027: search visibility first pass

### Baseline (before any change)
- <what was measured, with numbers and where they came from>

### Decided by <owner>, 3 Feb 2027
- <decision actually made by the human>

### Open, for <owner>
- <question waiting on a human answer>

### Done / live since 3 Feb 2027
- <what changed, where, how it was verified>

### Next
- <one to three next steps>
```

Why this shape works:

- **Baseline and results** give the next session real numbers instead of vibes.
- **Decided by <owner>** separates a human decision from an agent's idea. Never move an agent suggestion into this list unless the human said yes.
- **Open, for <owner>** is the only place open questions live, so they don't get lost in chat.
- **Done / live** says how it was checked. "Live" means checked on the live thing, not "pushed".

## Who decided what

When more than one person or agent works on a project, mark the source inline:

- `(A)` / `(Owner)` — the human said or decided this.
- `(C)` — an agent proposal; **not decided** until the human says so.

Or write it out: "Proposals (agent): …", "Confirmed by owner (date): …". The marker matters more than the letter. It stops an agent's suggestion from being read as an agreed fact two sessions later.

## Status lines

If a project is paused, planning-only, or read-only, put it in bold at the top of both the brief and the notes:

```md
**Status 1 Jan 2027: paused (owner).** Start with `docs/resume.md` before doing anything.
**Status 28 Dec 2026: planning only. Write no code, install nothing until the owner says start.**
```

Agents are eager. A clear status line is the cheapest way to stop work that should not happen yet.

## Update in the same turn

When the human decides something, update the notes and the affected brief immediately, not at the end of the session and not "later". Same-turn updates are the difference between memory and a rumor. If the decision touches several docs, fix all of them and say what you touched.

When a doc and a brief disagree, the detailed doc wins and the brief gets fixed. Say this rule in the brief so agents know what to trust.

## Handover

For work that spans sessions, keep a short handover section (often the top of `NOTES.md` or `docs/handover.md`):

- What is online / merged / deployed right now, with how it was checked.
- What is half done and where it lives (branch, worktree, file).
- What is open and who owns the answer.
- What comes next, in one or two lines.

A good handover lets a new session start with "continue" and nothing else.

## Dry facts: dated, sourced, re-checked

- Put a date on anything that can change: "Live services (as of 28 Dec 2026): …", "Health check passes as of 3 Feb 2027".
- Name the source when it is not obvious: a URL, a commit, a command that produced the number.
- Old entries stay as history. If a fact is replaced, write the new one above; don't silently rewrite the old section.
- Unknowns are written as unknown: "Unknown: hosting region — ask the owner. Do not guess." Never fill a gap with a plausible invention.
- Keep secrets out. A note may say "token is in the password manager entry '…'", never the token.

## Archive instead of rot

When a section is no longer relevant, move it to an archive section or file. Don't leave stale instructions where an agent will read them as current. If a note contradicts current reality, delete or mark it superseded; the next session cannot tell which line is outdated.
