# 08 · Orchestration and models: cheapest model that does the job

This is the engine room: how work gets planned, delegated, and reviewed, and which model does what.

## The rule

**Always use the cheapest model that can reliably do the task.**

Not the cheapest model for everything — the cheapest one that can finish *this* task. Pay for thinking where thinking is the bottleneck. Use something fast and cheap for the typing around it. Re-evaluate whenever a tool or model gets cheaper or better. There is no loyalty to a vendor, a harness, or a model name.

Two consequences:

- **Don't buy one model to do both jobs.** Planning, decomposition, hard debugging, and review need the strongest model you have. Well-scoped execution usually does not.
- **Don't lock the workflow to a model or harness.** Notes are Markdown files, work is git, workers are CLI processes. Any harness that can read the notes and run a shell can take over tomorrow.

## Current stack (Jan 2027 — an example, not a prescription)

| Role | What I use now | Why |
| --- | --- | --- |
| Orchestrator | Claude Code + Opus 5.6 | Strongest planning, debugging, and review; long context; drives shell, git, and background workers. |
| Workers | OpenCode CLI + `opencode-go/deepseek-v4.1-flash` | Fast, cheap, good enough for bounded tasks with clear acceptance criteria. |
| Third harness | Antigravity (Gemini) | Planning and architecture on new builds, and a second opinion; reads the same briefs, follows the same git rules. |
| Fan-out | Up to **5 workers** in parallel, each in its own git worktree | Wall-clock speed on disjoint tasks; small reviewable diffs. |

I'm harness-independent: mostly Claude Code and OpenCode, Antigravity when it fits. Models and tools get swapped as prices and quality move — these names are dated so nobody reads them as permanent.

## Roles, not products

**Orchestrator (strong model).** Talks to the human, reads the briefs and notes, investigates the repo, splits the work, writes worker prompts, does the hard reasoning itself, reviews every diff, runs the merge checks, merges, updates notes. It does not hand-type boilerplate that a worker can type.

**Workers (cheap model).** Each gets one bounded task in its own worktree. It reads the brief, edits, runs targeted checks, commits locally, and reports. It never pushes, merges, deploys, or wanders outside scope. If blocked, it stops and reports.

**Human.** Sets direction, decides anything on the gate list (money, accounts, publishing, deleting), and has the final word where taste or risk is involved.

**Optional reviewer.** A second cheap or mid-tier pass — or the other harness — for an adversarial review of a risky diff. Use sparingly; the orchestrator still owns the merge.

## The loop

```text
human ⇄ orchestrator (Claude Code, strong model)
            │  plan, split, write prompts
            ├─ worker 1 (cheap) — worktree wt/task-a ─┐
            ├─ worker 2 (cheap) — worktree wt/task-b ─┼─→ lead reads every diff, runs checks
            ├─ worker 3 (cheap) — worktree wt/task-c ─┤        │
            └─ ... up to 5                            ┘        ├─ merge, remove worktrees
                                                             └─ update NOTES, report to human
```

1. **Orient.** The orchestrator opens in the main checkout and reads `AGENTS.md` and `NOTES.md`. If something needs a human decision, ask before splitting work.
2. **Fix the seams first.** Shared contracts, types, schema, or folder layout get done (or at least written down) before fan-out. One owner per area.
3. **Split into disjoint tasks.** Five tasks that touch the same file are not parallel; they are a merge conflict. Split by folder, package, or feature seam — or don't split.
4. **Create one worktree per task**, outside the main tree, on branch `wt/<slug>`:

   ```sh
   git worktree add "<worktrees>/<project>/<slug>" -b "wt/<slug>"
   ```

5. **Write the prompt** from [`templates/worker-task.md`](../templates/worker-task.md). One outcome, the folders allowed, the checks, the report format, what not to do. Point at the brief and docs; don't paste them.
6. **Spawn in the background** (command below). Up to five at once, and only as many as the orchestrator can review properly.
7. **The orchestrator works while they run.** It does the hard part, reviews finished diffs, sends follow-ups, runs the repo's checks. It does not sit idle waiting.
8. **Review every diff, then merge.** Read the diff, not just the worker's summary. Run the full checks at the merge boundary. Merge, remove the worktree (`git worktree list` should end clean), update `NOTES.md`, report to the human.

A full fictional run-through is in [`examples/walkthrough.md`](../examples/walkthrough.md).

## Spawning a worker

From Claude Code's Bash tool, Git Bash, or WSL, **inside the worktree**:

```sh
opencode run \
  --model opencode-go/deepseek-v4.1-flash \
  --auto \
  --title "<short task name>" \
  "<prompt>" </dev/null
```

- **`</dev/null` is not optional.** Without redirected stdin, `opencode run` waits for input and hangs. This is the most common gotcha.
- `--auto` lets it edit and run tools without interactive prompts. Scope it with permissions ([`templates/opencode.project.json`](../templates/opencode.project.json)) and the prompt.
- `--title` names the session, so logs and follow-ups stay findable.
- Run from the worktree directory (or make the worktree the first line of the prompt) so it cannot touch the main checkout.
- Several of these run in the background at once — that is the whole parallel setup. Never point two workers at the same worktree.
- On PowerShell, redirect stdin from null explicitly, or run through Git Bash. `opencode run` must never start with its input open.
- Windows git gotcha: never pipe `git commit` into something that stops reading (like `| head`). The hook gets killed and the commit silently fails.

## What a worker prompt must contain

See [`templates/worker-task.md`](../templates/worker-task.md) and the filled-in [`examples/worker-task-example.md`](../examples/worker-task-example.md). At minimum:

- where the worktree is, and that scope is limited to `<folders>`
- the one outcome, stated as behavior — not "do some refactoring"
- what to read first (brief and docs)
- done criteria and the targeted checks to run
- report format: files changed, commands run, pass/fail, exact errors, anything skipped
- explicit "do not": push, merge, rebase, edit lockfile/schema, install paid services, touch outside scope
- "if you are blocked after two attempts, stop and report"

## When to delegate — and when not to

Delegate when the task is well-scoped, the acceptance criteria are checkable, the area is disjoint from other work, and verification is cheap.

Do it yourself (orchestrator or human) when:

- explaining the task takes longer than doing it (one-line fixes, a quick lookup)
- there are no clear acceptance criteria (taste, architecture, strategy, open-ended design)
- the task is high-risk and the boundaries are not understood yet — do a spike first, then delegate the well-understood parts
- every task collides on the same files (lockfile, schema, one big file)
- you cannot verify the result cheaply

Five is a cap, not a target. Two good parallel tasks beat five invented ones.

## The escalation ladder

1. **No model at all.** Scripts, templates, and deterministic checks first.
2. **Cheap worker.** Well-scoped edits, tests, docs, mechanical refactors, exploration with a short feedback loop.
3. **Retry with better context, then a stronger model.** If a worker fails twice on the same problem, stop asking it nicely. Give it the failing output, or move the task up a tier.
4. **Orchestrator / strongest model.** Ambiguous requirements, tricky debugging, architecture, risky diffs, and writing the worker prompts.

Cheap models fail at ambiguity and long feedback loops, not at coding. Give workers precise tasks and fast checks. Failing twice is the signal to escalate.

## Cost and quality guardrails

- Expensive tokens plan and review; cheap tokens implement. Point workers at the brief so they don't re-derive the architecture from scratch.
- Targeted checks while iterating, full checks once at the merge boundary. Say what ran and what was skipped.
- Don't let a worker spin: two failed attempts, then report.
- Freeze shared files during parallel work: one owner for lockfile, schema, generated files, and shared interfaces.
- Workers are not trusted to merge: the orchestrator reads every diff; workers never push or merge.
- If a task outgrows one worktree, stop, shrink the task, or replan it under the orchestrator.
- The same rule applies to the orchestrator: don't pay for a stronger model than the job needs.

## Harness independence

Everything above survives switching tools:

- Briefs are Markdown (`AGENTS.md`), not tool-specific config.
- Tool-specific config (for example OpenCode permission rules) is optional hardening, not the source of truth.
- Work happens in git worktrees, so any CLI that can run an agent in a folder can be a worker.
- The orchestrator's harness can change next week; the briefs, notes, worktrees, and review rule stay.

If the user has only one harness, the shape still works: the orchestrator session spawns cheap runs of that same harness (CLI in the background or subagents) instead of calling a second tool. See [`07-tool-map.md`](07-tool-map.md).
