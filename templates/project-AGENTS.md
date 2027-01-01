# <Repo name>

<One or two lines: what this is, who it is for.>
<Status line if it matters: "**Status 3 Feb 2027: beta, used daily.**" or "**Paused — read `docs/resume.md` first.**">

## Non-negotiables

- <Hard rule that protects the product or users, e.g. "agent actions are always visible", "never auto-checkout", "no telemetry".>
- <Security or data rule that must never be broken.>
- <Only real rules. If you would not reject a PR over it, delete it.>

## Read first

- `<README.md>` / `<docs/architecture.md>` — <why>. If anything here disagrees with it, that doc wins and this file gets updated.
- `<QUESTIONS.md>` / `<docs/plan.md>` — <open decisions>.

## Where things are

- `<dir>/` — <what lives here>
- `<dir>/` — <what lives here>
- `<config or contract file>` — <what it controls>

## Commands

```sh
<install command>
<dev command>
<test command>
<typecheck / lint / build commands>
```

`<which of these>` must pass before a change is done.
<Anything that looks like a command but must not be run, e.g. "don't run dev in CI".>

## Rules

- <Real constraint, e.g. don't edit generated files; don't fork vendor code; no new dependencies without asking.>
- Ask the owner before: <accounts, money, deploys, publishing, deleting>.
- Secrets live in <password manager / env>, never in the repo.

## Current state / open decisions

- <What is done, what is in progress, what is waiting on the owner.>
- <Link to the notes file if there is one.>
