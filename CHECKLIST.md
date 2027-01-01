# Checklist

## Before you write

- [ ] I read [`docs/00-principles.md`](docs/00-principles.md) and [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md).
- [ ] I looked at what the user already has: instruction files, config dirs, folder tree, repos, tools.
- [ ] I asked at most five questions in one message, or I already have what I need.
- [ ] I chose at most three patterns to apply, and can say why each one earns its place.
- [ ] I showed the user the proposed file list and got a yes (unless they already said go ahead).
- [ ] I know which files are new and which I am merging into.

## While writing

- [ ] Every path, command, and name is the user's own. Nothing copied from examples.
- [ ] Briefs are maps: where things are, what to read first, hard rules, how to verify. No tutorials, no step-by-step recipes, no duplicated docs.
- [ ] Each brief starts with what the thing is and, if relevant, a dated status line.
- [ ] Rules that are only "be careful" or "write good code" are deleted.
- [ ] No secrets, tokens, private hostnames, or personal data anywhere. Credential notes say where, never what.
- [ ] Global brief is under ~80 lines; project brief around a page.
- [ ] Facts are dated, decisions name the owner, proposals are marked as proposals, open questions stay open.
- [ ] Existing files were merged, not replaced.
- [ ] Anything tool-specific is optional hardening; the portable part (briefs, notes, git) comes first.
- [ ] If parallel workers are part of the plan: one worktree per task, a bounded worker prompt, a cap of at most five, and the lead-reviews-every-diff rule are written down.

## Before you call it done

- [ ] I checked the instruction files are in locations the user's tool actually loads.
- [ ] Relative links and paths in new files exist.
- [ ] I tried the files on the pilot project: ask what a fresh agent would read first; it should point at the right brief and docs.
- [ ] I told the user what changed, what I skipped, what needs their review, and the next single step.
- [ ] I did not install anything, create accounts, or touch files outside the agreed scope.
