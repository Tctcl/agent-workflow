# 02 · Folder layout: a monorepo without the monorepo

## The problem

You have many projects. Some are a single repo. Some are a product with a repo, a marketing repo, a brand repo, and a shared framework. You want agents to work in each part without stepping on the others, and without one giant repository where every change is coupled and every deploy ships everything.

## The pattern

**One big folder tree, many small git repositories.** The root is a plain directory, not a repo. Category folders are plain directories. An umbrella folder holds a brief and several independent repos side by side. Each repo has its own `.git`, its own brief, its own history.

```text
Projects\                      ← plain folder, NO .git
├─ products\
│  ├─ product-a\               ← brief: AGENTS.md, not a repo
│  │  ├─ app\ ●                ← repo + own AGENTS.md
│  │  ├─ marketing\ ●          ← repo (draft-only workspace)
│  │  └─ notes\                ← plain docs, no git
│  ├─ product-b\ ●             ← one repo, one brief
│  └─ product-c\               ← umbrella folder + brief
│     ├─ framework\ ●          ← shared repo (other sessions don't edit)
│     ├─ app\ ●
│     └─ sites\                ← plain (customer work)
├─ personal\
│  ├─ web\  site-x\ ●  site-y\ ●
│  ├─ tools\  tool-x\ ●
│  └─ _archive\  old-site\ ●
├─ labs\                       ← experiments: repos + throwaway folders
├─ unity\  game\ ●
└─ _discovery\                 ← scratch notes
```

`●` = has its own `.git`. In the real tree this was around 35 repos and exactly zero at the top.

## The layers

| Layer | Is a repo? | Job |
| --- | --- | --- |
| Root (`Projects/`) | No | Just the tree. Never opened as one repo; no root `.git`. |
| Area (`products/`, `personal/`, `labs/`, …) | No | Navigation and orientation. Optional area brief if the area has shared facts. |
| Umbrella (`products/product-c/`) | No | Has a brief and child repos. Explains ownership, links, shared facts. |
| Repo (`framework/`, `app/`, `marketing/`) | Yes | Own `.git`, own brief, own PRs, CI, deploy, access. |
| Plain subfolder (`notes/`, `sites/`, `_archive/`) | No | Docs, prototypes, archived work. No history of its own. |
| Scratch (`labs/experiment/`) | Maybe | Throwaway project with its own brief and log; delete when done. |

## Why this beats one big repo here

- **Independent deploys and history.** A marketing tweak does not touch app history; a framework change does not ship a site.
- **Independent agent sessions.** One agent per folder, bounded by the brief. Two sessions rarely collide.
- **Access and blast radius.** Private repos stay private; a worker can be given one worktree and nothing else.
- **Readable tree.** Opening `products/product-c/framework` or `personal/web/site-x` tells you where you are.

## Rules of thumb

- **Repo boundary = independent history or deploy.** If it gets pushed, versioned, deployed, or accessed separately, it can be a repo. If it is just docs for the umbrella, leave it a plain folder.
- **Only nest inside a plain folder or a repo you own.** An umbrella folder can contain many repos as siblings. A repo can contain ordinary subfolders. Do not create a repo inside another repo's tracked tree (gitlinks/submodules) unless you actually need submodules.
- **A brief at the level where you open the agent.** Umbrella and repo briefs are common; area briefs only when there is something to say.
- **Cross-session changes go through a request file.** If area A wants a change in area B, write it to B's request file (or tell the owner). Do not edit another owner's repo.
- **Worktrees live outside the tree.** Parallel tasks get `Worktrees/<project>/<task>` (or the tool's worktree directory), branched from the repo. The main tree stays clean.
- **Archive, don't delete, when in doubt.** Move old things to `_archive/` and mark them read-only in the brief.
- **Don't force a repo too early.** A brand-new idea can be a plain folder with a brief and a log in `labs/`; promote it to a repo when it needs history or a deploy.

## Scratch experiments

For testing a new tool, a model, or an idea, make a throwaway project in `labs/`:

- Its own short `AGENTS.md`: what is being tested, tool path, how to discover its commands, write confinement, how to verify, where to log.
- A `TESTLOG.md`: newest on top, what was tried, exact errors, what worked, rough edges.
- Local `opencode.json` if the test needs a tool or MCP only for this folder, confined to this folder.
- Delete the folder when done; it is not a product and nothing links to it.

## What not to do

- No `.git` at the root.
- No "everything repo" that mounts every project as a submodule.
- No duplicate checkout of the same repo in two places without saying which is canonical.
- No deep nesting just for symmetry: `category/product/repo` is enough; three levels of empty folders with briefs is not.
