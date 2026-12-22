# Hermes Needs Assessment

Reviewed: 2026-12-22, noon America/Chicago (18:00 UTC).
Scope: general Hermes host/default-profile audit. No SentinelTech operational systems or protected transcripts queried. No production settings, services, or schedules changed.

## Changes against the previous nightly snapshot

Compared `6ba95a2:nightly-snapshot.md` (2026-12-21 18:30 UTC) with `76af0c5:nightly-snapshot.md` (2026-12-22 14:00 UTC), then checked live state.

- Default model changed from scalar `gpt-5.5` to explicit `openai-codex / gpt-6.1-sol`; live default config matches today's snapshot.
- Hermes version unchanged: v0.22.3+22552.ga6d60ed, local a6d60eda2aa6. CLI still reports an update available; no numeric upstream backlog verified.
- Snapshot sessions increased from 413 to 415; snapshot skills remained 172. These are snapshot-source counts, not default database totals.
- Snapshot disk utilization stayed 59%; available disk rounded from 40G to 39G. Snapshot available RAM decreased from 9.0Gi to 7.1Gi; live memory remains adequate.
- Snapshot cron section changed from `default` to `main_agent`, creating a scope mismatch. Its absence of default jobs does not mean those jobs were deleted. Live `/root/.hermes/cron/jobs.json` confirms default jobs exist.

## New or newly verified gaps

### 1. Daily briefing authentication failures need follow-through

Default job `77e7ff41d6d7` last completed on December 21 with `HTTP 401: User not found`; metadata records a 69-failure streak. Today's run is executing successfully through tools, but final scheduler status and Telegram delivery cannot be verified from within the still-running job. Do not describe the job as fully recovered yet.

### 2. Reporting definitions and freshness need cleanup

The two audit documents were last reviewed July 12 and contained stale version, hostname, kernel, disk-capacity, and model claims. This review replaces those claims with live evidence.

- Default `state.db` at collection: 359 sessions / 7,655 messages; counts can increase during this run.
- Default local skills tree: 178 `SKILL.md` files.
- Today's nightly snapshot: 415 sessions / 172 skills.
- Today's wiki generator: 222 sessions / 13,801 messages / 17 topics.

These sources use different inventories; do not subtract them to claim growth or data loss. Fix snapshot profile attribution and document each counter's source before trend analysis. The old `action-plan.md` also has unchecked initial push/cron setup entries despite those functions now demonstrably operating; it is historical, not a trustworthy current backlog.

### 3. Dashboard remains unavailable; workspace had a transient timeout

- Gateway health on 8642, wiki on 9090, and Honcho health on 8000 returned HTTP 200.
- Workspace on 4000 timed out on the initial 8-second probe, then returned HTTP 200 in 0.064 seconds on retry. Investigate only if this recurs; it is not confirmed down.
- Dashboard on 9119 refused connection. Bridge port 19119 is listening, but that does not establish a healthy dashboard backend.

### 4. Uncommitted work remains in other repositories

- `/root/hermes-workspace`: modified/untracked operations-chat, profile/test, generated and backup files; local tracking ref reports 18 commits behind origin/main.
- `/root/honcho`: modified lockfile and untracked bootstrap/service/test/backups.
- `/root/ECC`: modified `yarn.lock`, newly noted compared with the July audit.

No changes made to these repositories. Tracking-ref divergence was not refreshed from those remotes.

### 5. Notion is reachable, but the task picture is stale

Paginated search returned 2,134 visible objects and no visible pages edited today (America/Chicago day starts 06:00 UTC). Direct database queries confirm:

- Projects Database: `Sales Team Agents` and `YouTube Upload Automation` remain In Progress, both last edited March 24, 2026.
- Task List: `(untitled)` is To Do and `Take Fig on a walk` is In progress, both last edited October 27, 2023.
- Search and direct database results differ for some legacy objects; use database-query results for its active task list, not search alone.

These labels do not establish present-day activity or completion. Route current business priorities/ownership to `main_agent`; no task statuses were changed.

## Improvements and healthy areas

- Wiki regeneration recovered today: default job metadata says `ok`, transcript reports 222 sessions / 13,801 messages / 17 topics, and `site/index.html` is nonempty at 26,525 bytes with today's 12:00:30 UTC mtime. Yesterday's authentication failure is historical, not today's result.
- Nightly research sync succeeded at 08:00 CST and committed `76af0c5`; watchdog also reports `ok` today.
- Host has no failed systemd units; gateway and Tailscale are active. Gateway warning-priority journal check since local midnight returned no entries.
- Background notifications are now `concise`, improved from July's `all`; tool progress remains `all`. No display settings changed in this audit.
- Disk: 59% used, 39G available. RAM: 7,338 MiB available at collection. Swap: 449 MiB used. No resource emergency observed.

## Carry-forward items (not newly completed)

- Interactive, Founder-approved Hermes update assessment; do not update/restart production from this cron.
- Diagnose missing dashboard backend if dashboard access is required.
- Review other repositories' uncommitted work and workspace divergence without overwriting it.
- Session auto-pruning remains disabled despite 90-day retention config; agree retention before any destructive cleanup.
- STT remains configured for local `base`; end-to-end voice-note delivery was not tested today.
- Refresh Notion statuses and reconcile the real active task source with `main_agent`.

Historical July business ideas are not automatically promoted to today's unfinished work without newer evidence.
