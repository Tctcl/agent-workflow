# Example: the folder tree, anonymized

Names are replaced with generic labels. `●` marks a folder with its own `.git`.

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

## What each layer is for

| Layer | Example | Repo? | Purpose |
| --- | --- | --- | --- |
| Root | `Projects\` | No | The tree. Never opened as one repo. |
| Area | `products\`, `personal\`, `labs\` | No | Navigation. Optional brief if the area has shared facts. |
| Umbrella | `products\product-c\` | No | A brief + several independent repos (framework, app, brand). Explains lanes and shared facts. |
| Repo | `app\`, `framework\` | Yes | Own `.git`, own brief, own history, PRs, deploy. |
| Plain folder | `notes\`, `sites\` | No | Docs or work that does not need its own review/deploy trail. |
| Scratch | `labs\experiment\` | Maybe | Throwaway test with its own brief + `TESTLOG.md`. Delete when done. |

## What the layout buys

- Every `●` is its own unit of history, review, deploy, and access.
- Open an agent in `product-c/framework` and it gets the framework brief, plus up the chain the umbrella and any area/global notes; it does not silently wander into `app`.
- The tree itself is readable: `products/product-c/app` tells a human and an agent where they are.
- No root `.git`, no submodules: the umbrella folder is just a folder that contains sibling repos.

## Real-world scale

In the setup this repo describes: about 35 repos across the whole tree and zero at the top. Umbrella folders typically hold two to five repos (app, marketing, brand, framework, docs). Most repos have their own `AGENTS.md`; folders without an agent working in them usually do not.

## Scratch project shape

```text
labs\tool-test\
├─ AGENTS.md        ← what is tested, tool path, how to discover commands, confinement, verification
├─ TESTLOG.md       ← newest on top: worked / failed (exact error) / rough edges
├─ opencode.json    ← optional: project-only MCP confined to this folder
├─ examples\        ← small inputs
└─ export\          ← outputs to look at
```

Everything there is disposable; nothing links to it and it is deleted when the test is over.
