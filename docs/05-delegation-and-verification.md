# 05 · Delegation, gates, and verification

## Human gates

Write the list once, in the brief, in plain words. Typical gates:

- Spending money, starting paid services or trials, changing plans or quotas.
- Creating accounts, changing access, DNS, domains, or credentials.
- Publishing or sending anything outside: posts, messages, emails, PRs to other people's repos, public repos, releases.
- Deleting data, force-pushing, rewriting history, merging to main, deploying to production.
- Anything the project's brief marks as decided by the owner.

Good rule: **the agent drafts, the human sends.** A marketing repo is a good example: agents write posts into `posts/drafts/`, the human copies and posts them, then moves the draft to `posts/posted/` with the URL. No agent ever posts, replies, or signs up for anything. This removes a whole class of mistakes without slowing anything down.

If an agent is blocked by a gate, it writes down what it wanted to do and why, and waits. It does not look for a workaround.

## Staying in your lane

When several sessions or agents work in one tree, each brief should say what it owns and what it must not touch:

- **Owns:** the repos, sites, and services this session may change.
- **Does not touch:** neighboring workstreams' repos; say which and where their briefs are.
- **Requests:** if a change is needed in another owner's repo, write it to a request file (or tell the human), don't edit it yourself.
- **Shared facts:** name, labels, location wording, prices, links must agree between workstreams; fix contradictions through the owner.
- **Shared resources:** if two sessions use one resource (a browser profile, a deploy slot, a device), say only one can use it at a time and what to do when it is busy.

A request file is cheap and works:

```md
# Requests to <owner>

- [ ] 3 Feb 2027 — `site/copy.md`: change the launch line to match the new name. Why: shared fact. Source: <link>.
```

## Delegating to worker agents

For bigger tasks, a lead session can hand bounded work to workers. What makes it work:

- **A worktree per task.** Branch `wt/<task>`, separate folder, only the folders named in the task. Remove it after merge. The main checkout stays clean.
- **A bounded prompt.** What to change, which folders it may touch, what done looks like, which checks to run, and what not to do. Link to the brief instead of repeating it.
- **A small cap.** Two to four workers at once, not twenty. One owner per area; shared contracts frozen while parallel work runs.
- **Scoped permissions.** Workers get a project config that denies pushing, subagents, and unnecessary MCP servers. Protected paths (auth, billing, CI, infra, policy) are listed in the brief and off-limits.
- **The lead reviews every diff.** Tests run, diff read, result verified. Workers do not merge and do not push. The human merges.

Workers report back: files changed, what was run, exact failures, what is left. "I think it works" is not a report.

## Verification before "done"

A change is done when it has been checked, not when it has been written.

- **Run it.** Tests, typecheck, lint, build. Many repos say which of these must pass before a change is done; if the repo has no tests, run the program or the command and check the output.
- **Say what you ran and what you skipped.** If something could not be tested, say so plainly. An agent that reports "tests pass" when it only ran one of them is worse than one that says "couldn't run e2e".
- **Look at the result.** For UI, visuals, docs, emails, anything a human will see, render or export it and actually look at the output. A generated file existing is not the same as it looking right.
- **Check claims against the source.** Numbers, URLs, dates, quotes, license names, API behaviour: from the source, a command, or a test, not memory. If it cannot be checked, mark it unverified.
- **Check the live thing when you say live.** "Deployed" means the deployed URL responds with the expected content, not that the deploy command exited zero.
- **Don't move the goalposts.** If a test fails, fix the cause or report it. Don't weaken the test or delete it to get green.

## Reporting

End with a short, concrete report:

- What changed, where (paths), and why.
- What was run and what passed/failed/skipped.
- Exact error text for anything that failed, and what was tried.
- Open questions for the human.
- The single next step.

Log findings where the next session will look: `TESTLOG.md` for experiments, `NOTES.md` for decisions, handover for state. A report that only exists in chat is lost.

## Safety nets

- **Commit or snapshot before risky edits.** Small commits, clear messages.
- **Keep experiments in their own folder.** Don't test an unproven tool on a production repo; use `labs/`.
- **Confine file access when a tool supports it.** Read/write roots are better than trust.
- **Delete scratch projects when done**, especially ones with credentials or copies of private data.
- **When in doubt, ask.** One short question is cheaper than a revert.
