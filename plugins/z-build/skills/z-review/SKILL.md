---
name: z-review
description: Use when a change is implemented and tests pass and you want fresh-context eyes on the diff before handing it off — the mandatory review beat of z-build, also usable on its own. Also use for a teammate's PR (teammate-PR mode). Triggers on "review this", "review the changes", "review the diff", "fresh eyes on this", "review PR 1234", "review <name>'s PR".
---

# z-review

## Overview

Get a genuine fresh-eyes pass on the finished diff, then triage what comes back.

**Core principle: fresh context is the whole point.** You wrote the code, so you can't unsee your own intent — you read the diff as you meant it, not as it is. A subagent starting cold reads what's actually there. This is the one place in the lean loop a subagent earns its tokens, which is why it's mandatory.

## Pick the mode

| Whose diff | Mode |
| --- | --- |
| **Ours**: what this session (or the user) just built, usually uncommitted | **Own-diff** (below): one fresh subagent hunting bugs in the diff. |
| **A teammate's PR**, which their own AI review has probably already been over | **Teammate-PR**: follow [teammate-pr.md](teammate-pr.md). It skips the diff-only bug hunt the author already ran, and reviews intent, blast radius, local house knowledge, test quality, and runtime instead. |

When it's ambiguous, ask "whose diff is this?" A PR number, a `pr-<n>` worktree, or a teammate's
name means teammate-PR mode.

## Run the Review (own-diff mode)

Dispatch **one** fresh subagent (general-purpose, with file-reading and shell access) using the prompt in [reviewer-prompt.md](reviewer-prompt.md). It assembles the full change itself — committed, staged, unstaged, and untracked, since z-build leaves work uncommitted — reads the changed files for context, and returns findings classified by severity — correctness/security bugs first, then reuse/simplification/efficiency — each tagged **CONFIRMED** (traced) or **PLAUSIBLE** (suspected).

**In the same message, dispatch two more fresh subagents in parallel:**

- the **security lens** ([security-lens.md](security-lens.md)), which reads the change as an attacker. Skip it only when the diff has no executable surface (docs, comments, test-only, styling), and say so.
- the **conventions lens** ([conventions-lens.md](conventions-lens.md)) on a mid-tier model (`model: "sonnet"`), which checks the diff against the repo's written conventions. Skip it only for docs- or comments-only diffs.

Three subagents, one pass each: bugs, security, conventions. Don't fan out more reviewers than that for an ordinary change.

**Other reviewers:** for a large or high-stakes diff of your own, add the built-in `/code-review` (a verification pass, PR-number targets). Suggest it; the user launches it. Don't use it for a teammate's PR: it asks the same generic question the author's review already answered. A repo-local reviewer agent pinned to a weaker model, or carrying its own copy of the conventions, is the weakest option: weaker reasoning and drifted rules.

## Triage With Rigor

Findings are input, not orders. For each one:

1. **Verify it against the code.** Confirm the issue is real and the reviewer understood the context. Fresh-context reviewers miss intent and invent problems that aren't there. Budget effort by the confidence tag: spot-check a **CONFIRMED** finding; treat a **PLAUSIBLE** one as a hypothesis to verify from scratch.
2. **Check scope.** A finding on code the change didn't touch goes to the user as tech debt to log, not into this change.
3. **Decide.** Real → fix it. Wrong or not worth it → say so, with the evidence for why. Don't implement a change you can't justify just because a reviewer suggested it.
4. **Fix the real ones one at a time**, then re-run the tests (the TEST iron law still holds: show real output).

Push back when the reviewer is wrong — performative agreement produces worse code than no review.

## Hand Off

When findings are resolved and tests are green, stop. **Do not stage, commit, or push** — hand the clean working tree back for the user to review and commit.

Quality cleanups beyond bug-hunting (reuse, dead weight, altitude) are `z-simplify`'s job — run it after this pass if the diff grew past its task.

## Common Mistakes

- **Reviewing it yourself instead of dispatching** — you can't get fresh context on your own work. That's why this exists.
- **Implementing findings blindly** — verify each against the code first; push back on the wrong ones.
- **Fanning out many reviewers** — bugs, security and conventions is the whole set for an ordinary diff.
- **Folding security into the bug reviewer** — it gets a line's worth of attention there. Keep it a separate subagent.
- **Skipping the re-test after fixes** — a fix is a change; re-run and show evidence.
- **Committing the result** — never; hand off the working tree.
- **Running own-diff mode on a teammate's PR** — it repeats the review the author already ran. Use teammate-PR mode.
- **Posting to a teammate's PR** — never. Hand the findings over with comment-ready wording; the user posts.

## Model fit

Needed at every tier. A model can't get fresh context on its own work, however capable it is. Teammate-PR mode matters at every tier too: a stronger model makes the author's self-review better, which makes a repeat of it worth less. See [MODEL-FIT.md](../../../../MODEL-FIT.md) for which plugins to install per model tier.
