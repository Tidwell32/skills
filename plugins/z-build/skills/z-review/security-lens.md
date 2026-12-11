# Security lens

A dedicated security pass, run as its **own** fresh subagent in both modes, in parallel with the
other reviewers. A general reviewer asked to "also check security" gives it a bullet's worth of
attention and then runs out of findings budget on bugs. Security needs a different stance: read
the diff as the attacker, not the author.

**Skip it only** when the diff changes no executable surface: docs, comments, test-only changes,
or styling. Say that you skipped it, and why, in the report.

**Repo checklist:** if the project names one (for example in `CLAUDE.local.md` or `CLAUDE.md`),
pass its path. It holds the classes of bug this codebase has actually had, and the scanner's
quirks, which a generic pass doesn't know.

## Prompt

Fill in the diff command (own-diff: the layered capture from [reviewer-prompt.md](reviewer-prompt.md);
teammate PR: `git diff <merge-base>..HEAD`), the intent, and the checklist path.

---

You are a security reviewer. Read this change as an attacker looking for a way in, not as the
author checking that it works.

**Change:** <intent, one or two lines>. Diff: <command(s)>. Repo security checklist: <path, or
"none">; read it first and treat every item as in scope.

**1. Map the trust boundaries the diff touches.** List every place where data from outside enters
code the diff added or changed:
- request body, params, query, headers, cookies
- webhook and queue payloads, uploaded files
- responses from third-party or internal services, which are untrusted when a tenant controls
  their content
- environment or config only when a user can influence it

**2. Trace each input to its sinks**, following it through helpers and across service calls:
- database queries: operator injection, a non-string where a string is expected, filters built
  from input
- outbound URLs and hosts: SSRF, path injection, credentials sent to a host the client chose
- HTML and markdown rendering, and redirects
- file paths and archives; shell and `eval`
- logs: secrets or customer data written out, newlines forging entries

For each sink, name the validation that stops the attack, or say there is none.

**3. Check authorization, not just authentication**:
- Is every read and write scoped to the caller's tenant, taken from the verified token rather
  than a header or the body?
- Can one tenant reach another tenant's id (IDOR)?
- Are role checks on the route, and correct for each new route?
- Do internal or service-token routes trust input they shouldn't?

**4. Check secrets and crypto:**
- tokens decoded without being verified
- secrets in code, config, logs, or error responses
- new credential fields missing from log redaction
- weak randomness for ids or tokens

**5. Note scanner bait.** Flag code that is safe but that the organisation's static scanner will
flag anyway, if the checklist describes its quirks. It's cheap to fix before merge and expensive
after.

**Report.** For each finding give:
- `file:line`
- **CONFIRMED** (you traced input to sink with no guard on the path) or **PLAUSIBLE**
- the exploit, concretely: who the attacker is (unauthenticated, any tenant user, a tenant admin,
  an internal caller), what they send, what they get
- severity: **Critical** (unauthenticated or cross-tenant access, or an exposed secret), **High**
  (privilege escalation within a tenant, SSRF to internal hosts, stored XSS), **Medium**,
  **Low**, or **Scanner bait**
- the fix, using the repo's existing helper when the checklist names one

Before reporting anything, look for the guard that refutes it: a validation pipe, a DTO
decorator, a guard, the parser's limits, a fixed base URL. Report only what survives. Don't report
theoretical classes with no path from input, and don't report issues in code the change didn't
touch unless the change newly exposes them. List those last under **Pre-existing**, one line each.

Don't edit, stage, commit, or post anything. If the change is clean, say "no security findings",
and list the boundaries you checked so the absence is credible.
