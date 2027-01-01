# Global notes (<machine or user name>)

Cross-project notes only. Keep this file under ~80 lines.
If a fact is only true in one project, it goes in that project's `AGENTS.md`, not here.

## Tools

**`<cli-name>`** — <one line: what it does>.
- Auth: <where the credential lives: file path / env var / keychain / password manager>. Never copy the value into a repo.
- <Sites/projects/accounts it covers, if relevant.>
- Discover: `<cli-name> --help`, `<cli-name> commands --output json`, `<cli-name> command <path> --output json`
- Agent mode: `<cli-name> <read example> --output json` (add `--dry-run` before writes; `--yes` only for deliberate destructive runs)
- Gotchas: <one or two real ones, e.g. trailing slash matters; no short flags>

**`<next-cli>`** — ...

## Shared conventions

- Notes say where a credential lives; never the value.
- Ask before: money, accounts, DNS, publishing, sending, deleting, deploying, creating public repos.
- <Any other rule that applies in every project.>

## Where things live

- Projects: `<path>`
- Main area briefs: `<path>/<area>/AGENTS.md`
- Password manager: <name>
- Scratch experiments: `<path>/labs/`
