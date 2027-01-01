# Global notes (workstation)

Fictional example of a global brief. Cross-project only — project facts live in each project's brief.

## Site metrics CLI (`metrics-cli`)

Installed 12 Jan 2027. On PATH (`<home>/.local/bin`). Details are also in the team brief and the marketing brief.

- **What:** search and site metrics for the marketing sites.
- **Auth:** service-account JSON at `<home>/.config/metrics-cli/account.json`. The wrapper sets `METRICS_CLI_CREDENTIALS_FILE`, so `metrics-cli ...` just works. Never copy the key into a repo; the same identity is in the password manager as "Site metrics CLI".
- **Properties:** `site:alpha.example`, `site:beta.example`, `site:gamma.example`.
- **Discover:** `metrics-cli commands --output json`, `metrics-cli command <path> --output json`, `metrics-cli doctor --site site:alpha.example`.
- **Read example:** `metrics-cli report overview --site site:alpha.example --days 28 --output table` (flags are long form only, no `-o`).
- **Writes:** only sitemap submit/delete exist; ask the owner first.

## Image optimizer (`imgtool`)

- **What:** converts PNG/WebP/AVIF and reports sizes.
- **Auth:** none.
- **Discover:** `imgtool --help`, `imgtool formats`.
- **Safe mode:** `imgtool convert in.png --format webp --out out.webp --dry-run`; writes only inside the given `--out` folder.
- **Gotcha:** without `--out` it overwrites next to the source.

## Image/screenshot browser MCP

Shared browser profile at `<home>/.config/browser-mcp/profile`; only one session can use it at a time. If it is locked, tell the owner instead of retrying.

## Shared conventions

- Notes say where a credential lives; never the value.
- Ask the owner before: money, accounts, DNS, publishing, sending, deleting, deploying, creating public repos.
- Scratch experiments go in `<projects>/labs/<name>/` with a short `AGENTS.md` and `TESTLOG.md`, deleted afterwards.
