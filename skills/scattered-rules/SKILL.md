---
name: scattered-rules
description: Find business questions the code answers in more than one place (hours, limits, who may do what, status, timers and server asks, retries, money, dates) across the whole app and any companion repo, such as a browser extension. Ranks copies that disagree first and names the one place that should own each rule. Use for "scattered rules", "same rule in many places", "one rule one home", or as a pass in pr-review and full-review-weekly.
---

# Scattered Rules

Goal: every business question has one home. Find the questions that are
answered in several places, each copy written on its own, because the copies
drift apart and the gaps become bugs.

Example that started this skill (GrrrGrowth, a job-alert app, 2026-12-03): "is it inside the
member's checking hours?" was decided in four places: the Job Alerts page, the
checks-stopped alarm, the live-update pass and the window-focus reloads. Only
two applied it, and only when live updates were up. Pages kept asking the
server all night when live updates broke.

## Rules register

The register is the list of every business rule and its one home:
`docs/rules-register.md` in the app repo.

```markdown
# Rules register

| Rule (plain words) | Home (one file) | Used by | Checked |
|---|---|---|---|
| Is it inside the member's checking hours? | lib/.../checking-hours.rules.ts | job alerts page, alarm, extension | 2026-12-07 |
```

- **Register exists**: Step 1 starts from it. Any code that decides a listed
  rule outside its Home is a finding, no judgement call needed. Also check the
  register itself: a Home that no longer exists or no longer decides the rule
  is a finding; a rule found in Step 1 that is not listed is a finding
  ("add to register").
- **Register missing**: do not create it in the repo. Write a draft
  (`rules-register.draft.md`) next to the findings file, one line per rule
  found, Home = the place that should own it. The user decides whether to
  adopt it.
- Never edit the register from a review. Suggest only.

## Modes

- **Whole app** (default, weekly): scope = the repo plus any companion repo,
  such as a browser extension (for example `../<repo>-extension`). Run it module by module (below),
  never as one read of the whole app.
- **One module** (`module <name>` argument): only the collect step for that
  module. Used to test cost, or to resume.

## Module by module (whole app)

A copy usually sits in a different module from the rule's home, so a module
pass alone cannot judge. Two steps:

1. **Collect**, one helper per module, one at a time (never parallel). Module
   = a folder in the modules folder (`lib/modules/*` or `src/modules/*`) plus
   its page folder (`components/<module>`, `app/**/<module>`), and the
   extension as one more module. The helper writes
   `scattered-rules/collect/<module>.md` in the run dir: one line per decision
   the module makes:
   `question in plain words | file:line | inputs | conditions around it`.
   Search first, read only the hits; do not read whole folders.
   Leftover folders not in any module (shared, ui, app root) = one more
   "shared" collect.
2. **Merge**, one helper, reads only the collect files (small), groups lines
   asking the same question across modules, then runs Steps 3-4 on the groups
   and writes the findings file. It opens code only to confirm a difference.

Tick each collect in `PROGRESS.md` as its file lands, so a run that runs out
of tokens resumes at the next module.
- **Diff** (`diff` argument, pr-review): for each decision the diff adds or
  changes, search the whole repo (and extension) for other places that decide
  the same thing. Report only groups the diff touches. With a register: flag a
  listed rule decided outside its Home, and a new rule the diff adds that is
  not listed ("add to register in this change").

## Before reading

The local checkout can lag behind. Run `git fetch` and read code as of
`origin/main` where it differs (`git show origin/main:<path>`). A finding about
code that is already fixed on origin/main is wrong (2026-12-07: a scan called a
pushed fix missing because the local copy was stale).

Mark a difference "maybe deliberate" when a code comment, test name or doc
explains it. The caller verifies every finding against the code before fixing.

## Step 1: list the questions

Build the list from what the app says it does, not from file names:

1. Every term in `GLOSSARY.md` (or `GLOSSARY-MAP.md` contexts).
2. Every export and constant in `*.rules.ts`, `*-rules.ts`, `limits*`,
   `plans*`, `constants*` files, and status/enum lists.
3. These families, always, even if nothing above names them:
   - **Time**: time zone, "today", day/week boundaries, working or checking
     hours, quiet hours, expiry, "how long ago".
   - **Limits**: daily caps, quotas, plan limits, rate limits, max lengths.
   - **Who may**: plan gating, admin only, owner checks, feature on/off.
   - **Status**: deriving a label or state from facts (e.g. "stopped",
     "stalled", "paused") in more than one place.
   - **Asking the server**: timers, polling, refresh on focus/visibility,
     retries, backoff, live-update fallbacks. Every independent asker is a
     candidate copy of "when do we ask".
   - **Money**: prices, costs, currency, rounding.
   - **Same input checked twice**: client and server validating the same field
     with different rules.
   - **Same fact in words**: help text, emails or docs stating a number or
     rule the code also defines (limit, interval, hours).

## Step 2: find every place that decides each question

Search for the term, its constants, its magic numbers (`60_000`,
`5 * 60 * 1000`, `24`, a limit value) and its code shape (`setInterval`,
`addEventListener("focus")`, `visibilitychange`, `getHours()`,
`Intl.DateTimeFormat`, `>=` against a limit, role/plan checks). Include the
server, the browser code and the extension.

A **copy** = code that computes the answer itself. Calling one shared function
is not a copy. Showing a value the owner returned is not a copy.

## Step 3: group and compare

Group copies by question. A group needs 2+ copies. For each group, compare:
inputs used, edge cases (midnight, time zone, zero, limit exactly hit, tab
hidden, signed out, offline), and the conditions around the check (e.g. "only
when live"). Write down every difference.

## Step 4: name the owner

For each group name the one place that should own the rule: the module's
rules file or its front door (workflow file, architecture rule 14). The other
copies call it. Across app and extension: one side owns it; the other gets the
answer from it, or a contract test pins both to the same values.

## Severity

- `critical`: copies disagree and a member sees a wrong result, loses data, is
  charged wrong, or the server is asked when it should not be (cost/outage).
- `important`: copies disagree only on edge cases, or one copy misses a
  condition the others have.
- `minor`: copies agree today; drift risk only.

## Not findings

- The same literal used for unrelated meanings (two different `60_000`s).
- Tests and fixtures.
- One owner plus thin callers.
- Generated or synced files that come from one source.

## Output

Write to the file the caller gives (default `code-review/{DATE}/scattered-rules.md`).
One line per group, review finding format:

```
severity | scattered-rule | file:line (+N more) | question; copies: a, b, c; differ: ... | owner: path; others call it
```

Below the lines, list each group's copies with `file:line` so a fixer can find
them. End with a 30-second summary: max 3 numbered lines, each saying what
happens to the member or the money, in everyday words, no file names.

Return to the caller only: `<file path> | crit n | imp n | minor n`.
