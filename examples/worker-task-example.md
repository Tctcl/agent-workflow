# Example: a filled-in worker prompt (fictional)

This is what the orchestrator might send to a cheap background worker for the fictional Pantry app from [`brief-example.md`](brief-example.md). The template is [`templates/worker-task.md`](../templates/worker-task.md).

```text
You are a worker on the `pantry` repo at `../Worktrees/pantry/import-tests` on branch
`wt/import-tests`. Work only inside that worktree and only in the scope below. If you are
blocked after two attempts, stop and report instead of looping.

Read first:
- AGENTS.md in the worktree root
- docs/architecture.md (recipe file format and the Markdown importer contract)

Task:
Add round-trip tests for the recipe Markdown importer: exporting a recipe and importing it
again must produce an equal recipe object for every recipe currently in `app/fixtures/`.

Scope:
- Allowed: `core/parser/` and `core/parser/*.test.ts` only.
- Do not touch: `app/`, `sync/`, `docs/`, `package.json`, `pnpm-lock.yaml`, the main checkout.

Constraints:
- No new dependencies.
- No network calls in tests.
- Follow the existing test style in `core/parser/scale.test.ts`.
- Commit locally with Conventional Commits when done.

Done when:
- `pnpm --filter core test` passes.
- Every fixture in `app/fixtures/` (read-only for you) is covered by at least one round-trip test.
- Failing cases, if any, are described precisely — do not change the parser to make a test pass
  unless the bug is clearly in the importer and covered by the task.

Report back:
- Files changed and why.
- Commands run and pass/fail; exact error text for anything failing.
- Fixtures with a round-trip mismatch: name, input, actual vs expected.
- Anything skipped or still open.

Do not:
- Push, merge, rebase, deploy, or delete anything.
- Install dependencies or paid services.
- Edit files outside the scope above.
```
