# 06 · Adaptation playbook (for the agent)

Follow this after reading [`00-principles.md`](00-principles.md) and the repo's root `AGENTS.md`. The goal is a small, real improvement that fits the user, chosen together with them, not a copy of this repo.

The user may be unsure about any of this. They may be stuck between "should I copy your setup?" and "I'll build my own from scratch", or afraid that changing anything means losing their workspace. Your job is to make that choice small, concrete, and theirs.

## Say this early

In your first message, before or alongside your questions, make it plain:

> I won't replace your setup or copy someone else's. First I'll look at how you work now, then show you what your workspace could look like and a couple of ways to get there. You decide how much changes. Nothing is deleted or moved without your say-so.

## Phase 1: Discover (read only)

Look before asking. You are trying to learn: which agent tool(s) and models they have access to, what instruction files already exist, how projects are laid out, where the git repos are, what tools/skills they already have, how they keep notes today, and what their current pain is.

Useful checks (use the user's shell; on Windows try `pwsh` or `bash` as available):

```sh
# instruction files (home + a sensible depth below the projects root)
find ~ -maxdepth 3 \( -name AGENTS.md -o -name CLAUDE.md -o -name GEMINI.md \) 2>/dev/null
# agent config dirs
ls -la ~/.config/opencode ~/.codex ~/.claude ~/.gemini ~/.cursor 2>/dev/null
# folder layout + where the repos are
find <projects-root> -maxdepth 3 -name .git -type d 2>/dev/null
find <projects-root> -maxdepth 2 -type d 2>/dev/null
# existing skills, commands, MCP config
ls -la ~/.claude/skills ~/.config/opencode/skills <projects-root>/.opencode 2>/dev/null
# which agent harnesses are installed
which claude opencode codex gemini 2>/dev/null
```

Read: existing briefs, READMEs, notes or handover docs, a recent commit log if a repo has one. Open config files only to learn tool names and structure; never read credentials into your notes or output.

Do not write anything in this phase. Note what already works: an existing `CLAUDE.md` full of good history should be merged into, not replaced. Messy can be working; not every odd folder needs fixing.

## Phase 2: Ask (at most five questions, one message)

Ask only what discovery could not answer. Offer defaults so the user can say "whatever".

1. Where do your projects live, and what are the main areas or products?
2. Which agent tool(s) should this work for? (OpenCode, Claude Code, Antigravity, Codex, Cursor, more than one?)
3. What is actually getting in your way right now, and what must an agent never do without asking? (money, accounts, publishing, deleting, deploying, specific repos?)
4. How much are you willing to change right now: (a) keep everything, add a few notes, (b) tidy one area, (c) try a fresh structure beside the old one? There is no wrong answer.
5. Which project should be the pilot? Pick one that is active and not on fire. Anything you already have that I should preserve or read first?

If the user already answered something, skip it. If they do not care, choose the default, say so, and move on.

## Phase 3: Mirror it back

Before designing anything, tell the user what you found, in plain words:

- **What they have:** how the workspace is laid out, where the repos are, what instructions already exist.
- **What already works:** do not break or "clean up" these parts.
- **What is actually getting in the way:** two or three concrete problems, not a list of everything that could be nicer.
- **What you might leave alone on purpose.**

Ask: "Did I get that right? What did I miss?" A correction here is worth more than a perfect plan built on a wrong picture.

## Phase 4: Design options and discuss

Only after the user confirms your picture, show what their workspace could look like. Give **two or three levels**, not one forced design:

| Level | What it means | Example |
| --- | --- | --- |
| **Small** | Keep the current tree. Add one or two things where they help. | A global note, one brief in the busiest repo, a `NOTES.md` |
| **Tidy one area** | Restructure one product or folder group. Leave the rest alone. | Umbrella folder with a brief, briefs per repo, worktrees for one project |
| **Fresh start** | New structure beside the old, old tree archived and read-only. | New root/category folders, migrate one project at a time |

For each option, say concretely: what the workspace would look like (a small tree or a before/after), what changes, what stays, what you would do first, and what you would **not** touch yet. Then recommend one and ask which level and which pilot project they want.

Match their pain to the smallest pattern that helps:

| Symptom | Pattern | Start with | Details |
| --- | --- | --- | --- |
| Every session starts from zero; agent forgets decisions | Briefs + notes | `AGENTS.md` in pilot repo + `NOTES.md` | [`01`](01-briefs.md), [`03`](03-memory-and-decisions.md) |
| Projects are a mess; agent edits the wrong folder | Layered folder tree with briefs at the right level | A tree overview + umbrella briefs | [`02`](02-folder-layout.md) |
| Agent keeps making things up about the project | "Read first" pointers, dated facts, open questions | Repo brief with status line | [`01`](01-briefs.md), [`03`](03-memory-and-decisions.md) |
| Agent acts outside its lane or posts/does risky things | Human gates + draft-only workspaces + scoped config | List of gates in brief; project config | [`05`](05-delegation-and-verification.md), [`04`](04-tools-skills-secrets.md) |
| Agent cannot use your internal tools | Global tool note with discovery + safe flags | One entry per tool | [`04`](04-tools-skills-secrets.md) |
| Long repeated instructions bloat the brief | Skill or slash command | One skill from a repeated procedure | [`04`](04-tools-skills-secrets.md) |
| Parallel agents collide | Worktrees, scoped permissions, request files | Worktree rule + off-limits list | [`05`](05-delegation-and-verification.md) |
| Agents are slow, expensive, or one model does everything | Cheapest-capable-model split: orchestrator + background workers | Add a `## Workers` section to the pilot brief; write one worker prompt; start with one worker | [`08`](08-orchestration-and-models.md) |
| The setup is tied to one tool or vendor | Harness independence | Canonical `AGENTS.md` + git worktrees; tool-specific config stays optional hardening | [`07`](07-tool-map.md), [`08`](08-orchestration-and-models.md) |
| You want to test a new tool safely | Scratch project in `labs/` with brief + log | `TESTLOG.md` | [`02`](02-folder-layout.md), [`04`](04-tools-skills-secrets.md) |
| Shared facts contradict between projects | One canonical source + request file | A "shared facts" block | [`02`](02-folder-layout.md), [`05`](05-delegation-and-verification.md) |

Explicitly list what you are **not** doing yet and why. One working brief in the pilot project is a better outcome than ten empty templates.

### If the user wants a reset

A reset is allowed, but it is a migration, not a wipe.

1. **Inventory first.** What exists, where it lives, what is still needed.
2. **Archive, don't delete.** Copy or move the old workspace into an archive folder, or leave it where it is and mark it read-only. Make sure a way back exists.
3. **Build the new structure beside it.** New folders, briefs, notes. Do not scaffold dozens of empty folders for projects that do not exist yet.
4. **Move one project at a time.** Start with the pilot. Take the useful rules from old files into the new brief; leave the rest in the archive.
5. **Run it for real on the pilot** before moving anything else. If it does not help there, adjust before scaling.
6. **Only then** archive or remove the old copy, when the user says so.

A clean start with no migration is just a different flavor of the same mess.

## Phase 5: Agree the first step and the plan

Once the user has picked a level and a pilot, send a short plan before writing:

```md
Plan (you picked: small change + pilot repo X)
- new: <path> — <one line, why it earns its place>
- merge into: <path> — <what changes>
- config: <path> — <what it restricts/enables; global change? flag it>
- not doing yet: <pattern> — <one-line reason>

After this: <what the user should try first>
```

Rules for the plan: files only in the agreed scope; anything global (home config, skills dir, MCP config) flagged as global and confirmed separately; no installs; no accounts. Wait for a clear yes. If the user's original prompt already said "just do it", proceed, but still keep the change small.

## Phase 6: Apply incrementally

Order of work:

1. **Global note first**, only if they do not have one or it is missing tool facts. Keep under ~80 lines. Tools, credential locations, shared conventions. Nothing project-specific.
2. **Umbrella / area brief** only where several repos share facts or ownership.
3. **Pilot repo brief** from [`templates/project-AGENTS.md`](../templates/project-AGENTS.md), filled with real facts. Merge into an existing `AGENTS.md` / `CLAUDE.md` if present; do not duplicate the README.
4. **Notes / handover** for the pilot project: [`templates/NOTES.md`](../templates/NOTES.md). Seed it only with what is actually known. Leave open questions open.
5. **Scoped config** only if the user has a real risk to prevent. Use [`templates/opencode.project.json`](../templates/opencode.project.json) as a model for OpenCode; map to the tool otherwise.
6. **Worker conventions** only if they actually run parallel agents: add a `## Workers` section to the project or umbrella brief (spawn command, worktree path, branch pattern, cap of up to five, lead reviews every diff). Use [`templates/worker-task.md`](../templates/worker-task.md). Never hardcode model names the user has not confirmed they can run; date the names you do write.
7. **A skill or command** only if they have a repeated procedure you already saw twice.

While writing: every fact has a source in the user's files or answers. If you do not know a fact, write an open question, not a guess. No examples' names, paths, or facts anywhere. Keep existing custom sections the user had; add yours around them. Move things with git or copy them; do not delete originals.

## Phase 7: Verify and hand back

- The files are in the location the user's tool actually loads (check [`07-tool-map.md`](07-tool-map.md), or ask the tool).
- Sizes are within budget; links and paths in new files resolve.
- Fresh-session test: ask "I am about to change X in the pilot project. Which files do you read first and which rules apply?" The answer should name the right brief, read-first docs, and gates. If it cannot tell, the brief is missing something concrete.
- If you can, run the agent from the pilot folder in a fresh session or subagent with read-only instructions and see what it loads.
- No secret, token, or private hostname appears in any file you wrote.

Then report:

- Files created / merged, with paths.
- What you skipped and why.
- What the user should review or correct (especially anything you had to assume).
- The single next step: usually "do one real task in the pilot project and update `NOTES.md` when you decide something."
- When to revisit: after a couple of weeks, delete rules that never mattered, fold new know-how into the brief or a skill.

## Anti-patterns

- Jumping to a proposed folder tree before looking at the user's workspace and mirroring it back.
- Writing files before the user has chosen how much they want to change.
- Copying this repo's structure wholesale, or writing briefs for folders with no projects.
- Treating "I want to reset" as permission to delete the old workspace.
- Replacing the user's existing `CLAUDE.md` / `AGENTS.md` with your own.
- Writing a 300-line rules file. Long is not good.
- Writing secrets or private hostnames into notes "so the agent can find them".
- Installing a CLI or MCP server, or changing global config, without being asked.
- Filling unknown facts with plausible-sounding details.
- Pitching parallel workers or a second harness before the repo has a brief and a way to check work.
- Hardcoding models or CLIs the user does not have, or presenting today's model names as permanent.
- Claiming a plan is "done" without checking the tool loads the files.
