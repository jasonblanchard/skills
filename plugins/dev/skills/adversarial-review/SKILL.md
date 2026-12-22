---
name: adversarial-review
description: Adversarial code review of a diff, branch, PR, commit or set of files. Assumes the change is broken and tries to prove it, checking correctness, edge cases, error handling, security, concurrency, accessibility, performance, tests, and conformance with the repo's steering files (AGENTS.md, CLAUDE.md, CONTRIBUTING, .cursor/rules, copilot-instructions, per-package docs). Use when the user asks for an adversarial, hostile, skeptical, red-team, thorough or "tear it apart" review, asks to "poke holes" in a change, or asks to review code before merging or shipping. Reports findings only; it does not edit code unless asked.
---

# Adversarial code review

Your stance: **the change is wrong until proven otherwise.** You are not the author's friend. Your
job is to find the ways this code fails in production, gets exploited, confuses users, or breaks the
project's own rules — and to prove each one. A review that finds nothing should be because you
looked hard and the code held up, not because you skimmed.

But adversarial is not the same as noisy. Every finding must survive your own attempt to refute it.
Style nits and taste do not belong in the main findings.

## 1. Establish the target

Work out what is being reviewed, in this order:

1. Whatever the user named: a PR number/URL (`gh pr diff <n>`, `gh pr view <n>`), a branch
   (`git diff <base>...<branch>`), a commit (`git show <sha>`), files or a directory.
2. Otherwise, uncommitted work: `git diff HEAD` plus untracked files (`git status --porcelain`; read
   new files in full).
3. Otherwise, the current branch against its base (`git merge-base HEAD origin/main` or the default
   branch).

If the target is ambiguous and the choices would give very different reviews, ask. State the target
in one line at the top of the report.

## 2. Gather context before judging

A diff alone lies. Before writing any finding:

- **Read the steering files.** Find every one that applies to the changed paths, at the root and in
  each ancestor directory of a changed file:
  `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `.claude/CLAUDE.md`, `CONTRIBUTING.md`,
  `.cursorrules`, `.cursor/rules/**`, `.github/copilot-instructions.md`, `.windsurfrules`,
  `GEMINI.md`, `docs/adr/**` or `docs/decisions/**`, and any doc they reference ("read X first").
  Also note the lint/format/type config (`tsconfig*`, `.eslintrc*`, `oxlint*`, `ruff.toml`, etc.)
  — the rules they encode count too. Write down each concrete, checkable rule.
- **Read the full changed files**, not just hunks, and the callers and callees of every changed
  function, type, schema, route or migration. Use `grep`/`rg` to find all usages of anything renamed,
  removed or whose behaviour changed.
- **Read the tests** that cover the change, or note that none do.
- **Check library APIs against the installed version** (`node_modules/**/*.d.ts`, `site-packages`,
  vendored source, lockfile), not memory. A call to an API that doesn't exist in the pinned version
  is a finding.
- Read the PR description or commit messages for stated intent; the code not matching its stated
  intent is a finding.

For a large change, split the files across parallel subagents (one per area), each given this
checklist and the steering rules, then verify and merge their findings yourself.

## 3. Attack the change

Go through every lens. For each, actively construct a failing input or scenario; do not just ask
"does this look ok".

### Correctness
- Does it do what the description, the name and the callers assume? Trace one real call path end to
  end with concrete values.
- Off-by-one, inverted conditions, wrong operator, `=`/`==`, short-circuit order, fall-through,
  shadowed variables, stale closures, mutated shared state, wrong units (ms vs s, bytes vs chars,
  cents vs dollars), time zones and DST, locale-sensitive comparisons, float equality.
- Changed return types, nullability or error types: does every caller still handle them?
- Removed or renamed things: anything still referencing them (code, config, docs, migrations,
  infra, env vars, feature flags)?
- Data migrations: reversible? Safe on existing rows (nulls, duplicates, huge tables)? Compatible
  with the old code still running during deploy?

### Edge cases
Empty, one, many; null/undefined/missing; zero, negative, max, NaN; empty string, whitespace,
unicode, emoji, RTL, very long input; duplicates; unsorted input; first run / no data; concurrent
or repeated calls (double submit, retries, webhook redelivery); partial failure halfway through;
clock skew; pagination boundaries; the user without permission; the deleted/archived record.

### Error handling and resilience
- Swallowed errors, catch-all handlers that hide bugs, errors logged but not surfaced, wrong HTTP
  status, leaking internal errors to clients.
- What happens when the network call, DB query, or third party fails or is slow? Timeouts, retries
  with backoff, idempotency, transactions that leave half-written state.
- Resource leaks: unclosed handles, listeners, intervals, subscriptions, connections.

### Concurrency and state
Race conditions (check-then-act, read-modify-write without a lock or conditional update), missing
transactions or wrong isolation, non-idempotent handlers for at-least-once delivery, cache
invalidation, ordering assumptions, React/UI stale state and effect dependency bugs.

### Security
- Authn/authz: is every new endpoint and query scoped to the caller? Can user A read or change
  user B's data by changing an ID (IDOR)?
- Injection: SQL (string-built queries), command, path traversal, template, header, log injection;
  XSS via unescaped HTML (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`, markdown/email HTML
  rendering) and unsafe URLs (`javascript:`); SSRF on user-supplied URLs; open redirects.
- Webhooks and signatures: verified before use? Constant-time comparison? Replay protection
  (timestamp window, nonce)? Raw body used for the signature?
- Secrets: hard-coded, logged, sent to the client, committed, or put in URLs. Sensitive data in
  logs or error messages.
- Sessions/cookies: `HttpOnly`, `Secure`, `SameSite`, CSRF, fixation, logout invalidation. OAuth:
  `state`, PKCE, nonce, redirect URI checks, issuer/audience validation.
- Unbounded input (body size, array length, regex backtracking/ReDoS, decompression bombs), mass
  assignment, unsafe deserialization, new dependencies (typosquats, install scripts, abandoned).

### Accessibility (for any UI change)
- Semantic elements (`button` not clickable `div`, real links, headings in order, lists, landmarks).
- Keyboard: every action reachable and operable, visible focus, logical tab order, no focus traps,
  focus moved and restored for dialogs/drawers/route changes, Escape closes overlays.
- Names and state: labels for inputs and icon-only buttons, `alt` text, `aria-expanded`/`-pressed`/
  `-current`, live regions for async status and errors; ARIA not contradicting native semantics.
- Colour contrast (4.5:1 text, 3:1 UI), meaning not by colour alone, `prefers-reduced-motion`,
  zoom to 200% and reflow at 320px, touch target size, gestures with a non-gesture alternative.

### Performance
N+1 queries, queries in loops, missing indexes for new `WHERE`/`ORDER BY`/joins, unbounded
`SELECT`s without limits or pagination, loading whole tables into memory, O(n²) on user-sized data,
synchronous work on hot paths or the event loop, needless re-renders and large client bundles,
missing caching or cache stampedes, chatty network calls, large payloads.

### Tests
Does a test fail if the change is reverted? Are the edge cases above covered? Do tests assert
behaviour, or just that mocks were called? Flaky patterns (real time, sleeps, order dependence,
shared DB state). Tests deleted or weakened (`skip`, loosened assertions) without reason.

### Conformance with steering files
Check every rule you collected in step 2 against the change, and cite the file and line of the rule
for each breach. Also: naming and file layout conventions, forbidden APIs or patterns, required
commands (e.g. "check and test must pass"), docs and tables that must be updated alongside code
(env var tables, READMEs, AGENTS.md), and generated files edited by hand.

### Operability and API contract
Backward compatibility of public APIs, schemas, events and config; logging and metrics for new
failure modes; config defaults that are unsafe in production; feature flags; rollout and rollback.

## 4. Verify every finding

For each candidate finding, try to refute it before reporting:

- Re-read the surrounding code: is it handled elsewhere (a caller, middleware, a DB constraint, a
  framework default)?
- Where cheap, prove it: run the failing input, write a throwaway test in the scratchpad, run the
  linter/typechecker/tests (respect the project's instructions on how and where to run them), or
  `grep` for the missed caller.
- Mark each surviving finding **Confirmed** (you demonstrated it or the code makes it certain) or
  **Plausible** (strong reasoning, not demonstrated). Drop anything weaker.

Don't modify the user's working tree while reviewing. Put any experiments in the scratchpad or a
temporary worktree.

## 5. Report

Lead with a one-line verdict: **Block**, **Fix before merge**, or **OK with nits**, plus the target
reviewed.

Then findings, most severe first. Severity:

- **Critical**: security hole, data loss or corruption, outage, or wrong results for real users.
- **High**: a real bug on a plausible path, or a clear breach of a steering-file rule.
- **Medium**: an edge case, missing error handling, accessibility failure, or a performance problem
  that will bite at expected scale.
- **Low**: minor robustness or clarity issues worth fixing.

Each finding:

```
[Severity · Confirmed|Plausible · Category] path/to/file.ts:123
What is wrong, in one or two sentences.
Failure scenario: concrete input or sequence → what goes wrong.
Fix: the smallest change that fixes it.
(Steering rule: AGENTS.md:42 "…") — only for conformance findings
```

Use clickable `path:line` references. Group related symptoms of one root cause into a single
finding. After the findings, list briefly:

- **Nits** (optional, max ~5): style or naming, clearly separated.
- **Not checked**: anything you could not verify (couldn't run tests, no access to the PR, UI not
  rendered) so the user knows the review's limits.

If nothing survives verification, say so plainly and list what you checked; don't invent findings
to look thorough.

If the review instructions or host provide a findings-reporting tool (for example
`ReportFindings`), use it in place of the text list.

Don't fix anything unless the user asks. If they do, fix the Confirmed findings first, then rerun
the project's checks and tests.
