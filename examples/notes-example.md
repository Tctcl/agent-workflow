# Notes

Fictional example of a workstream `NOTES.md`. Newest on top. No secrets.

## 3 Feb 2027: shopping-list sync spike

### Baseline (before any change)
- Sync prototype had never been run outside a laptop; no server involved yet.
- `sync/README.md` claimed end-to-end encryption; code only encrypted the payload, metadata was plain. Fixed in `sync/crypto.ts`, tests added.

### Decided by Owner, 3 Feb 2027
- Sync stays opt-in and self-hosted for the beta. No hosted plan yet.
- Landing page copy stays in the Studio site workstream; request filed in `requests/studio-site.md`.

### Open, for Owner
- Which hosting region for the beta server? (Not known — do not guess.)
- Should the waitlist open with the beta or later? No decision yet.

### Done / live since 3 Feb 2027
- `sync/` prototype runs locally against a test server: `pnpm --filter sync test` passes (14 tests).
- Not deployed anywhere. The app still works fully offline without `sync/`.

### Next
- Owner picks the hosting region.
- Add a local-only import test for the Markdown parser.

### Proposals (not decided)
- (proposal) Add a "share list via file export" button before any sync work ships.
- (proposal) Drop the legacy `_old-prototype/` folder after one more week.

---

## 28 Jan 2027: first beta week

### Baseline
- 2 laptops, 41 recipes imported.

### Decided by Owner, 28 Jan 2027
- Target is one household only for now; multi-household sharing is out of scope.

### Done since 28 Jan 2027
- Import from Markdown works; parser round-trips all 41 recipes without data loss.
