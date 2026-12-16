---
name: twelve-factor-audit
description: Monthly whole-app check against the 12 Twelve-Factor App rules (12factor.net). Grades each factor pass / partial / fail / unverified with file:line proof, runs read-only live checks (env var names per environment, live version), and flags anything that got worse since the last run. Use for "twelve-factor", "12 factor", "12-factor audit", or when full-review-weekly calls it.
---

# Twelve-Factor Audit

Goal: say how close the app is to all 12 factors, prove each grade with a file,
and catch drift since last time. Whole app, not a diff.

Rules change rarely, so run monthly or before a big launch.
`full-review-weekly` calls it once every 28 days.

## Safe by design

- Read-only. Never deploy, roll back, promote, migrate, seed or reset.
- Never print or save env var **values**. Names and which environment only.
- Live check fails (no CLI, no login, offline) → grade from repo, mark the
  live part `unverified`, go on.

## Step 0 — setup

1. DATE = today. Report: `code-review/{DATE}/twelve-factor-audit.md`.
2. Last report: `ls code-review/*/twelve-factor-audit.md | sort | tail -1`.
   Read its grade table. None → "first run".
3. Find the host: `vercel.json` / `.vercel/` → Vercel, `netlify.toml` → Netlify,
   `fly.toml`, `Dockerfile`, `render.yaml`, `wrangler.toml`, `Procfile`.
   A concern the host owns (scaling, signals, log collection) counts as pass
   when the repo clearly hands it over. Say so in the evidence.

## Step 1 — evidence per factor

Check each line. Every grade needs `file:line` proof.

| # | Factor | Check |
|---|---|---|
| I | Codebase | One repo per app (`git remote -v`). Test/live are deploys, not forks or long-lived diverged branches. Shared code comes in as a package, not copied files. |
| II | Dependencies | Lockfile committed. Runtime pinned: `engines.node` + `.nvmrc` / `.node-version` agree with host + CI. Host tools (`psql`, `docker`, …) listed and checked by a script. Docker images pinned, no `:latest`. No unpinned `npx tool` in scripts. |
| III | Config | No secrets or env-specific URLs in source (grep `sk_`, `pk_live`, `postgres://`, `https://` API hosts outside tests/docs). Env read through one validated module. `.env*` git-ignored. `.env.example` placeholders only. Every `process.env.X` in code is in `.env.example` (list the missing ones). |
| IV | Backing services | DB, email, payments, AI, storage attach by URL/key. Swap = config change. No user data on local disk at runtime (`fs.writeFile` outside scripts). |
| V | Build, release, run | `build` and `start` separate. Build does no DB writes or migrations. Each release has an id the app can report (version route, Sentry release). Rollback written down. |
| VI | Processes | Lasting data lives in outside storage (DB, object store). No per-user state in memory: module-level `Map` / `Set` / `let` caches of user data, in-memory sessions, in-memory rate limits or counters. No file written now and read on a later request. |
| VII | Port binding | Start command honors `PORT`. |
| VIII | Concurrency | App can scale out by adding copies (a bigger server is allowed, not the only path). Background work runs as cron / queue / worker, not `setInterval` in the web process. Two copies running the same job can't double-send or double-charge (idempotent or locked). |
| IX | Disposability | Fast startup, no heavy work at boot. Graceful shutdown (or host-owned). Outbound calls have timeouts. Interrupted jobs finish or retry safely. |
| X | Dev/prod parity | Covers local dev, test and live. Same DB engine + major version locally and live, same extensions. No local stand-in of another kind (SQLite vs Postgres). Images and CLI versions pinned. Push-to-live is minutes, not days. |
| XI | Logs | Logs go to stdout/stderr. No log files. Errors reach a tracker. Personal data scrubbed before it leaves. |
| XII | Admin processes | Migrations, seeds, backfills are committed scripts run with the same release, deps and config as the app. Starting one by hand is fine. Live runner is guarded (dry run, backup, confirm). No pasted ad-hoc SQL in docs. |

## Step 2 — live checks (read-only)

Run what exists, skip the rest:

- Vercel: `vercel env ls` → names per environment. Flag a name set in
  production but missing in preview (or the other way) that the code reads.
- Release check: `npm run --if-present release:status`. Else curl a version
  route if one exists. Record which commit each site runs vs `origin/main`.
- Host project settings: `vercel project inspect` → Node version matches
  `engines.node`.

## Step 3 — grade

Per factor: `Pass` / `Partial` / `Fail` / `Unverified`.

Severity of each gap:
- `critical` — can leak a secret, lose data, or leave no way back after a bad release.
- `important` — breaks on a busy day, a second server copy, or a new machine.
- `minor` — drift that will bite later (unpinned tool, stale doc).

Compare with the last report: each factor `better` / `worse` / `same`.
Any `worse` goes to the top of the report.

## Step 4 — write the report

`code-review/{DATE}/twelve-factor-audit.md`:

```markdown
# Twelve-Factor Audit — {DATE}

Score: {pass}/12 pass · {partial} partial · {fail} fail · {unverified} unverified
Last run: {date or "first run"} — {better n} better · {worse n} worse

## Got worse since last run
{factor, was → now, why; or "none"}

## Findings
### {severity} — {one-line problem}
**Factor:** {#} — {name}
**Evidence:** {file:line, …}
**What goes wrong:** {plain words, small made-up example}
**Fix:** {smallest change that passes}

## Factor table
| # | Factor | Grade | Change | Evidence |

## Live checks
{what ran, result; what was skipped and why}

## Priority fixes
{numbered, critical first}
```

Also write one line per gap to the weekly finding format when called from
`full-review-weekly`:
`severity | operations | file:line | F{#}: issue | fix`

## Step 5 — tell the user

Short: score, anything worse, top fix, report path.
