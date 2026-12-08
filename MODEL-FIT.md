# Which z-skills to install, by model

Install plugins for what the model **can't** do on its own, not for everything the suite covers.
An installed skill that never triggers costs only its one-line description per session (roughly
50–80 tokens each), but it adds noise to skill selection and gives a false sense of coverage.

Re-check this when the model you run changes: a new release, a lower effort setting, a price
increase that pushes you to a cheaper tier, or a regression in how well it plans, debugs, or
delegates. Move down a tier when you notice the agent skipping steps it used to take.

## The two things every tier needs

| Plugin | Why no model makes it redundant |
| --- | --- |
| `z-map` | A model can't remember a codebase between sessions. The injected orientation and the key-files index are what keep a cold session from re-reading the tree. |
| `z-log` | Same reason, for decisions and gotchas. The *why* behind code isn't in the code. |

Both depend on maintenance: the hooks ask for a map refresh and worklog entries at wrap-up. Stale
memory is worse than none.

`z-review` (inside `z-build`) is the third near-universal one. A model can't get fresh eyes on its
own diff, however capable it is; only a subagent that starts cold can.

## Tiers

### Frontier at medium–high effort (e.g. Opus 5.5)

Install: **`z-map`, `z-log`, `z-build`** (for `z-review`), **`z-ground`**.

- Rely on the model for the build loop, debugging, planning, TDD, and delegation. It does these
  by default, and repo conventions belong in `CLAUDE.md` and memory, where they apply every time.
- `z-ground` stays because "check the installed version, don't code from memory" is the one
  habit worth enforcing even for strong models, especially on dependency-upgrade tickets.
- `z-build`'s other skills sit installed but dormant; that's the cost of `z-review` living in the
  same plugin. Invoke `z-tdd` or `z-debug` by name when a change is edge-case heavy or a bug
  won't yield.
- For teammates' PRs, use `z-review`'s teammate-PR mode, not a second generic review. The author's
  agent has already run that one. For large diffs of your own, add the built-in `/code-review`.
- Skip: `z-learn` (unless you want a teaching cadence), `z-commit`, `z-upgrade`, `z-subagent`.

### Mid-tier, or frontier at low effort / under cost pressure (e.g. Sonnet-class)

Add: **`z-subagent`**, **`z-upgrade`**, and invoke **`z-plan`** and **`z-debug`** deliberately.

- Delegation discipline starts to matter: without a return contract, subagent reports turn into
  dumps that cost more context than they save.
- Planning before editing and hypothesis-driven debugging stop being reliable defaults.

### Small / fast models (e.g. Haiku-class)

Install everything, and run the full **`z-build`** loop (explore → plan → TDD → implement →
review → simplify) rather than individual skills. Add **`z-commit`** for commit hygiene.

## Teaching

`z-learn` is a mode for the human, not a capability gap in the model. Install it at any tier when
someone wants to learn the codebase while building, rather than receive finished changes.
