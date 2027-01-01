# Worker task: <slug>

You are a worker on `<repo>` at `<worktree path>` on branch `wt/<slug>`. Work only inside that worktree and only in the scope below. If you are blocked after two attempts, stop and report instead of looping.

## Read first

- `AGENTS.md` in the worktree root
- `<docs/...>` — <what it covers>

## Task

<One outcome, described as observable behavior. Not "refactor stuff".>

## Scope

- Allowed: `<folders/files>`
- Do not touch: `<protected paths, lockfile, schema, other repos, the main checkout>`

## Constraints

- <Repo rules that matter for this task: no new deps, don't edit generated files, style, etc.>
- Commit locally when the work is done (Conventional Commits if the repo uses them).

## Done when

- <Behavior / tests / build criteria>
- Targeted checks run: `<command>` ...
- Full checks at the merge boundary are the lead's job unless stated here.

## Report back

- Files changed and why.
- Commands run, pass/fail. Exact error text for anything failing.
- Anything skipped or still open.

## Do not

- Push, merge, rebase, deploy, or delete anything.
- Install paid services or new dependencies.
- Edit files outside the scope above.
