# Teammate-PR mode

Use this for a PR someone else wrote. Assume the author already had their own Claude review the diff,
probably two or three times. A review that asks "is this diff correct?" again, with the same model
and the same repo `CLAUDE.md`, will return the same findings. This mode doesn't try to beat that
review on its own ground. It skips it and covers what a self-review can't see:

| Lens | What a self-review misses |
| --- | --- |
| **Intent** | The author's agent checks code against code. It rarely checks code against what the ticket asked for. |
| **Blast radius** | It reads the diff, not the callers, consumers, and sibling code outside it. |
| **House knowledge** | It has the repo `CLAUDE.md`. It doesn't have this reviewer's local map, worklog, tech-debt list, or memories. |
| **Tests** | It wrote the tests, so it checks that they pass, not that they would fail if the behavior broke. |
| **Security** | Self-reviews read the diff as the author ("does it work?"), not as an attacker. |
| **Runtime** | Its reviews were static reads. This one can run the code. |

It is also a **superset** of the author's review on one axis: a conventions pass checks the diff
against the repo's written rules, because "the author already ran that" fails whenever they didn't,
pushed after reviewing, or reviewed against older rules.

## Step 0: gather context (main session)

Run this from the PR's worktree (`wt pr <n>` or equivalent) when possible. Without a checkout you
can still read the diff, but the test and runtime steps are skipped; say so in the report.

```sh
gh pr view <n> --json number,title,body,author,baseRefName,headRefOid,files,commits,reviews,comments
gh api repos/{owner}/{repo}/pulls/<n>/comments --paginate   # inline review comments
git fetch origin <base> && git merge-base HEAD origin/<base>  # diff base; never the local branch
```

Collect:

- **Intent**: the PR description, plus the ticket's description and acceptance criteria if a ticket
  connector is available. Otherwise use the description alone and say so.
- **Already raised**: every existing review comment and review body, from humans and bots, and
  commit messages like "address review". These are the dedupe list.
- **Size**: if the diff is under ~150 changed lines, run one subagent with lenses A–C instead of
  three. Fan-out doesn't pay for itself on a small PR. The security lens always gets its own
  subagent, and so does the conventions lens.
- **Local knowledge**: the paths that exist among the codebase map (`.z/map/map.md`), the worklog
  (`.z/log/log.md`, `.z/log/archive.md`), any tech-debt file named in `CLAUDE.local.md`, and the
  user's memory directory. These are what make this review different, so pass the paths explicitly.

## Step 1: lens subagents, in parallel

Dispatch fresh subagents (general-purpose, read and shell access, no edits) in one message: lenses
A–C below, each with the shared preamble, plus the **security lens** from
[security-lens.md](security-lens.md) and the **conventions lens** from
[conventions-lens.md](conventions-lens.md) on a mid-tier model (`model: "sonnet"`). The conventions
lens gets the PR's diff and any extra convention sources the project names. Give the security lens the PR's diff, its intent, the repo
security checklist, and the dedupe list. Its own prompt doesn't use the "skip what a diff-only
review catches" rule: no security finding is too obvious to report.

**Shared preamble:**

> You are reviewing teammate PR #<n>, "<title>", by <author>, against `origin/<base>` (merge-base
> `<sha>`). The author's own AI review has already run on this diff, more than once, and separate
> reviewers cover written conventions and security. **Do not report what a diff-only bug review
> catches** (missing null checks visible in the hunk, local simplifications, typos), and don't
> report convention or style violations at all. The one exception is a Critical bug (data loss, a
> security hole, a broken contract), which you report however obvious it is.
>
> Intent: <PR description / ticket AC, verbatim>
>
> Already raised by reviewers (don't repeat these; mention one only if it's still unfixed at
> `<headRefOid>`): <dedupe list, one line each>
>
> Get the diff with `git diff <merge-base>..HEAD`. Read outside it whenever your lens requires.
> Don't edit, stage, commit, or comment on the PR.
>
> For each finding give: `file:line`; **CONFIRMED** (you traced the path) or **PLAUSIBLE**; what goes
> wrong, concretely; **why a self-review would miss it** (name the caller, map entry, memory, or
> missing test that shows it); and a suggested fix. Try to refute each finding before reporting it.
> At most 6 findings, most severe first. If your lens comes up clean, say so in one line.

**Lens A: intent and blast radius**

> 1. Requirements: list each requirement in the intent. For each, say whether the diff does it,
>    doesn't, or does something different. Flag scope the diff adds that the intent doesn't ask for.
> 2. Callers and consumers outside the diff: for every changed signature, DTO field, route, query
>    key, enum value, or emitted event, find its users in other files and services (frontend and
>    backend, inter-service clients, lambdas, E2E). Report the ones that break or now behave
>    differently.
> 3. Sibling instances: if the PR fixes a pattern in one place, grep for the same pattern elsewhere
>    and list any it missed.
> 4. External contracts: if the diff calls an external system, check what it assumes about that
>    system against the map's External contracts section (`<map path>`) and, where available, that
>    system's source.

**Lens B: house knowledge**

> Read these local sources first: <map path> (Conventions / gotchas, External contracts), <worklog
> paths> (Gotchas, Decisions), <tech-debt path>, and the memory files in <memory dir> (skim
> `MEMORY.md` and open the relevant ones). They hold this reviewer's standards and known traps, and
> the author's review never saw them. Report where the diff:
> - walks into a recorded gotcha or contradicts a recorded decision
> - adds to a recorded tech-debt item, or reimplements something the map names as the shared helper
> - breaks a standard in the user's memories that is stricter than the repo `CLAUDE.md`
>
> Quote the source line, with its path, for every finding. If a finding can't be tied to a local
> source, it belongs to another lens; drop it.

**Lens C: test quality**

> For each behavior the diff adds or changes, find the test that covers it. Then ask whether that
> test would **fail** if the behavior broke: mentally invert the key condition, drop the new branch,
> or return the old value. Report:
> - changed behavior with no test, ranked by how risky the gap is
> - tests that would still pass against a broken implementation (asserting on mocks, snapshotting
>   the bug, checking status codes but not effects, missing the DB-state check after a mutation)
> - repo test conventions the new tests skip (e.g. the 401/403/2xx role matrix, `ParseUUIDPipe`
>   cases, one DTO per spec), when `CLAUDE.md` names them
>
> Don't run the tests; the main session does.

## Step 2: evidence (main session, while the lenses run)

- Run the test suites for the workspaces the diff touches, and report real pass/fail output.
- Write a **click-through script**: numbered steps to exercise the change in the running app (pages,
  inputs, expected results, the edge case worth trying by hand). Exercising it is the user's step,
  e.g. `wt run pr-<n>`. Don't start the app yourself unless asked.

## Step 3: triage and report (main session)

Verify each finding against the code, as in the own-diff mode: spot-check CONFIRMED ones and re-derive
PLAUSIBLE ones from scratch. Drop anything that's already raised, generic, or wrong. Then report:

1. **Verdict**, in one line: approve / approve with comments / request changes.
2. **Findings** by severity, security ones included and ranked by their own scale, each tagged with its lens and its "why a self-review missed it" source.
   Give each a comment-ready sentence or two that the user can paste onto the PR.
3. **Conventions**: the conventions lens's violations as one compact list, minus any already raised.
4. **Requirements check**: the Lens A table, compressed to the gaps.
5. **Tests**: suite results, and the coverage gaps that survived triage.
6. **Click-through script.**
7. **Already raised**: one line saying how many existing comments the findings overlapped with,
   and any that are still unfixed.

**Never post to the PR.** The user decides what gets said and posts it. Don't edit the PR
worktree either; it's for review.
