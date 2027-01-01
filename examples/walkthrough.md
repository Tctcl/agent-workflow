# Example: one task, end to end (fictional)

The Pantry app from [`brief-example.md`](brief-example.md). The human gives the orchestrator a small feature request. Everything here is invented, but the shape is the real workflow.

## The ask (human → orchestrator)

> Add a "scale recipe by servings" feature to Pantry. Keep it simple.

The orchestrator is Claude Code on a strong model; the workers are cheap background runs of the OpenCode CLI.

## 1. Orient (orchestrator)

- Reads `AGENTS.md` and `NOTES.md`. Relevant rules: `core/` is pure functions, `sync/` is off-limits without asking, tests run with `pnpm --filter core test` and `pnpm test`, no new dependencies without asking.
- Checks `QUESTIONS.md`: nothing open blocks this. No need to bother the human.
- Looks at the code long enough to find the seams. The type for a scaled recipe belongs in `core/` (shared contract); the math belongs in `core/scaling/`; the UI belongs in `app/`; docs belong in `docs/`.

## 2. Fix the seam, then split

The orchestrator writes the shared `ScaledRecipe` type and an empty `scaleRecipe()` signature in `core/`, commits that to the main branch, and only then creates worktrees — so every worker starts from the same contract.

| Task | Worktree / branch | Touches | Runs in parallel? |
| --- | --- | --- | --- |
| Implement `scaleRecipe()` + unit tests | `Worktrees/pantry/scale-core` / `wt/scale-core` | `core/scaling/` | Yes |
| Servings input + scaled amounts in the UI | `Worktrees/pantry/scale-ui` / `wt/scale-ui` | `app/` | Yes |
| Update recipe format docs | `Worktrees/pantry/scale-docs` / `wt/scale-docs` | `docs/` | Yes |

Three disjoint areas, so three workers. The lockfile, schema, and `sync/` are named as off-limits in every prompt. Nobody edits the same file.

## 3. Spawn the workers

For each task:

```sh
git worktree add ../Worktrees/pantry/scale-core -b wt/scale-core
cd ../Worktrees/pantry/scale-core

opencode run \
  --model opencode-go/deepseek-v4.1-flash \
  --auto \
  --title "pantry-scale-core" \
  "<the worker prompt from templates/worker-task.md>" </dev/null &
```

The prompt says: work only in `core/scaling/`; read `AGENTS.md` and `docs/architecture.md`; done when `pnpm --filter core test` passes and the listed cases are covered; commit locally; report files changed, commands run, pass/fail, exact errors; do not push, merge, or touch anything else; after two failed attempts stop and report.

## 4. While they run

The orchestrator does not sit idle. It reviews the first diff that comes back, answers nothing from the workers (they cannot ask), and looks at the next task in the backlog. When each run finishes, it reads the diff — not just the summary.

## 5. Review and verify

- **Core worker:** diff is right except it rounds to two decimals. The orchestrator sends a short follow-up or fixes the one line itself — faster than another round trip.
- **UI worker:** mostly fine; one string ignores `docs/voice.md` ("No exclamation marks!"). The orchestrator fixes it.
- **Docs worker:** fine.
- The orchestrator runs the merge checks in the main checkout: `pnpm test`, `pnpm typecheck`, `pnpm build`. All pass. It notes that no browser check was run and says so.

## 6. Merge and close

- Merges the three branches, removes the worktrees, runs `git worktree list` — clean.
- Updates `NOTES.md`: feature shipped, rounding changed to one decimal, browser check still open, voice rule enforced in review.
- Reports to the human: what changed, what was checked, what was skipped, next step. No human gate was triggered (no money, accounts, publishing, or new dependencies).

## What did not happen

- No worker pushed, merged, or edited outside its area.
- The expensive model did not type the boilerplate; it wrote the contract and prompts, read the diffs, and owned the checks.
- No worker was asked to guess; the acceptance criteria were written down before anyone started.
- Only three workers were started. There were three real tasks, not five.
