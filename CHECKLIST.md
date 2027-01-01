# Checklist

## Before you propose anything

- [ ] I read [`docs/00-principles.md`](docs/00-principles.md) and [`docs/06-adaptation-playbook.md`](docs/06-adaptation-playbook.md).
- [ ] I told the user, or am about to tell them, that nothing is replaced or reset without their say-so.
- [ ] I looked at what they already have: projects, repos, notes, instruction files, agent config, tools, how they work now.
- [ ] I can name what already works and what is actually getting in their way.
- [ ] I asked at most five questions in one message, including how much they want to change.
- [ ] I mirrored back what I found and they confirmed it (or corrected it).
- [ ] I showed two or three options for the target workspace, not one forced design.
- [ ] The user picked a level and a pilot project. Nothing was written before that.

## While writing

- [ ] Every path, command, and name is the user's own. Nothing copied from examples.
- [ ] Nothing of theirs was deleted or overwritten. Existing files were merged; old things were archived or left alone.
- [ ] Briefs are maps: where things are, what to read first, hard rules, how to verify. No tutorials, no step-by-step recipes, no duplicated docs.
- [ ] Each brief starts with what the thing is and, if relevant, a dated status line.
- [ ] Rules that are only "be careful" or "write good code" are deleted.
- [ ] No secrets, tokens, private hostnames, or personal data anywhere. Credential notes say where, never what.
- [ ] Global brief is under ~80 lines; project brief around a page.
- [ ] Facts are dated, decisions name the owner, proposals are marked as proposals, open questions stay open.
- [ ] Anything tool-specific is optional hardening; the portable part (briefs, notes, git) comes first.
- [ ] If parallel workers are part of the plan: one worktree per task, a bounded worker prompt, a cap of at most five, and the lead-reviews-every-diff rule are written down.
- [ ] No model names or configs were copied from this repo. Anything dated or specific came from the user.

## If the user wants a reset

- [ ] I explained that a reset can be done without deleting anything first.
- [ ] Inventory and archive come before any scaffolding.
- [ ] The new structure lives beside the old one until the pilot works there.
- [ ] Migration happens one project at a time, with a way back.

## Before you call it done

- [ ] I checked the instruction files are in locations the user's tool actually loads.
- [ ] Relative links and paths in new files exist.
- [ ] I tried the files on the pilot project: ask what a fresh agent would read first; it should point at the right brief and docs.
- [ ] I told the user what changed, what I skipped, what needs their review, and the next single step.
- [ ] I did not install anything, create accounts, or touch files outside the agreed scope.
