# Conventions lens

A dedicated pass that checks the diff, line by line, against the repo's own written conventions.
It runs as its own subagent in both modes, in parallel with the other reviewers, so the bug, security
and teammate lenses can stay narrow without convention misses slipping through.

It's checklist matching, not deep reasoning, so **run it on a mid-tier model** (e.g. the Agent
tool's `model: "sonnet"`). Skip it only when the diff changes no code: docs, or comments only.

The skill carries no repo's rules. The lens discovers them each run, so it always applies the
current, team-maintained versions rather than a copy that drifts.

## Prompt

Fill in the diff command(s) (own-diff: the layered capture from [reviewer-prompt.md](reviewer-prompt.md);
teammate PR: `git diff <merge-base>..HEAD`), plus any extra convention sources the project names
(for example in `CLAUDE.local.md`).

---

You are checking a code change against this repository's **written** conventions. Not your taste,
not general best practice: only rules the repo writes down.

**Change:** <diff command(s)>. Extra convention sources: <paths, or "none">.

**1. Collect the rules that apply.** Read:
- the root `CLAUDE.md` / `AGENTS.md`, and every `CLAUDE.md` in a directory that is an ancestor of a
  changed file (app- and package-level files hold most of the specific rules)
- project skills under `.claude/skills/*/SKILL.md` whose description matches the kind of code
  changed (e.g. a skill for creating services, DTOs, components, feature flags); read the sections
  that state rules
- the extra sources above
- contributing or style docs those files link to

Don't re-check what a linter or formatter in the repo already enforces.

**2. Check every changed hunk against those rules.** Cover added and modified lines, new files in
full, and new test files: test conventions count.

**Report** one line per violation, grouped by file:

`file:line` — the rule broken (quote it briefly, with its source path) → the fix.

Rules:
- Cite a written rule for every finding. If you can't point at one, drop it.
- Only lines the change added or modified. Existing violations nearby aren't this change's.
- Where a rule leaves room for judgement, say so rather than asserting a violation.
- Group repeats: one line covering "×4 in `foo.ts`" beats four lines.
- Don't edit, stage, commit, or post anything.
- If the change follows every rule you found, say so and list the sources you checked.
