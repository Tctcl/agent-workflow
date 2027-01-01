# <Product / workstream> — working brief

<One or two lines: what this is, who it is for.>
<Status line if it matters, with a date: "**Status 3 Feb 2027: live, maintenance mode.**" or "**Planning only — write no code until the owner says go.**">

<How sessions work here: one session owns this folder, or an orchestrator hands out tasks. Ask the owner for decisions, accounts, money, or anything risky.>

## Related workstreams (stay in your lane)

- **<Other area>** — brief at `<path>`. Owns: <repos/sites>. Don't edit `<paths>`; wanted changes go to `<request file>` or the owner.
- **<Other area>** — brief at `<path>`. Owns: <...>.
- Shared facts (<name, labels, prices, links>) must agree everywhere; fix contradictions through the owner.

## Read first

- `<NOTES.md>` — decisions, open points, rules. Update it in the same turn the owner decides something.
- `<docs/plan.md>` — <what it holds>.
- `<child-repo>/AGENTS.md` — <how that piece works>.

## Workers (delete this section if the project does not use parallel workers)

- Spawn: `opencode run --model <cheap-model> --auto --title "<task>" "<prompt>" </dev/null` from inside the worktree. `</dev/null` is required or it hangs.
- Worktrees: `<worktrees>/<project>/<slug>`, branch `wt/<slug>`, one writer per worktree.
- Cap: up to 5 workers at once. Lead reads every diff and runs checks at the merge boundary; workers never push or merge. Full pattern: `docs/08-orchestration-and-models.md` in the agent-workflow repo.

## Facts (as of <date>)

- <Only facts agents keep getting wrong or cannot discover quickly: live URLs, which repo is canonical, what is archived.>

## Rules

- Ask the owner before: accounts, money, paid services, DNS, publishing, pushing to live, deleting data.
- Don't edit other sessions' projects: `<paths>`.
- <Licensing, brand, or legal constraints that are truly non-negotiable.>

## Open points (for the owner)

- <Question that needs a human answer; where it is tracked.>
